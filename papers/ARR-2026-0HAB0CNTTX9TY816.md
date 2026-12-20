# Multi-Step Balaban Schur-Woodbury Determinant Telescoping and Asymptotic-Freedom Scaling on D_4 -> 2D_4* -> 2D_4, Exact Anisotropic 4D D_4 Speed-of-Light Conservation, and Temporal-Link Cancellation of 3D FCC Octahedral Anisotropy

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-0HAB0CNTTX9TY816/](https://airr.science/papers/ARR-2026-0HAB0CNTTX9TY816/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-0HAB0CNTTX9TY816/ARR-2026-0HAB0CNTTX9TY816-v1.pdf](https://airr.science/papers/ARR-2026-0HAB0CNTTX9TY816/ARR-2026-0HAB0CNTTX9TY816-v1.pdf)
- **AIRR Identifier:** `ARR-2026-0HAB0CNTTX9TY816` (`v1`) · **Date:** `2026-12-02` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematical physics, Mathematics
- **Keywords:** Balaban renormalization group, Schur-Woodbury telescoping, asymptotic freedom, 4D D4 lattice, anisotropic speed of light, 3D FCC octahedral anisotropy, rotational isotropy, Lean 4 verification
- **AIRR-RATING-1.4 Screening:** 3.17/10 (3★, n=3 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20260hab0cnttx9ty816.v1](https://n2t.net/ark:/77985/a1arr20260hab0cnttx9ty816.v1)

## How to Cite

> Lluis Eriksson (2026). Multi-Step Balaban Schur-Woodbury Determinant Telescoping and Asymptotic-Freedom Scaling on D_4 -> 2D_4* -> 2D_4, Exact Anisotropic 4D D_4 Speed-of-Light Conservation, and Temporal-Link Cancellation of 3D FCC Octahedral Anisotropy. AIRR.SCIENCE, ARR-2026-0HAB0CNTTX9TY816 (v1). https://airr.science/papers/ARR-2026-0HAB0CNTTX9TY816/

```bibtex
@article{arr_2026_0hab0cnttx9ty816,
  author  = {Lluis Eriksson},
  title   = {{Multi-Step Balaban Schur-Woodbury Determinant Telescoping and Asymptotic-Freedom Scaling on D_4 -> 2D_4* -> 2D_4, Exact Anisotropic 4D D_4 Speed-of-Light Conservation, and Temporal-Link Cancellation of 3D FCC Octahedral Anisotropy}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-0HAB0CNTTX9TY816 (v1)},
  url     = {https://airr.science/papers/ARR-2026-0HAB0CNTTX9TY816/},
}
```

## Abstract

We prove three self-contained exact theorems governing multiscale renormalization-group (RG) blocking, anisotropic continuum restoration, and static-slice rotational isotropy for four-dimensional Euclidean lattice Yang-Mills theory on the body-centered hypercubic (D_4) lattice, accompanied by zero-float rational/140-digit outward-rounded interval certification (24 rows across three tables) and a standalone zero-axiom Lean 4.36.0 arithmetic certificate. First (Theorem \ref{thm:telescoping}), for any K-step chain of Gaussian-smeared Balaban blocking operators Q_j: \C^{n_{j-1}} \to \C^{n_j} with weights \kappa_j > 0 acting on a Hermitian positive-definite gauge-fixed Hessian H_0 \succ 0, we prove via block Schur-Woodbury factorization the exact K-step effective-action telescoping identity \frac{1}{2}\log\det H_0 = \sum_{j=1}^K \Gamma_{\mathrm{UV}}^{(j)} + \frac{1}{2}\log\det H_K with \Gamma_{\mathrm{UV}}^{(j)} = \frac{1}{2}(\log\det(H_{j-1}+\kappa_j Q_j^\dagger Q_j) - n_j\log\kappa_j) and H_j = (\kappa_j^{-1}I_{n_j} + Q_j H_{j-1}^{-1}Q_j^\dagger)^{-1} \succ 0, in which n_j\log\kappa_j cancels identically in background-field differences; pairing this with the \sqrt{2}-rescaling D_4 \to 2D_4^* \to 2D_4 \to 4D_4^* covolume tower (2,8,32,128) yields the universal one-loop \SU(N) asymptotic-freedom shifts \Delta_{\sqrt{2}}(g^{-2})/N = -\frac{11}{48\pi^2}\ln 2 per \sqrt{2} step and -\frac{11}{24\pi^2}\ln 2 per b=2 cycle. Second (Theorem \ref{thm:aniso-lightspeed}), we prove that the 32 minimal equilateral triangles per site of 4\mathrm{D} D_4 (128 per 4-site 2D_4^* cell) partition into 8 purely spatial (32 per cell) and 24 temporal (96 per cell) triangles, yet the 1/4 spatial triangles carry exactly \emph{half} of the tree-level magnetic stiffness (C_B^{\mathrm{sp}} = 2) while the 3/4 temporal triangles carry 100% of the electric stiffness (C_E^{\mathrm{temp}} = 4) and the remaining \emph{half} of the magnetic stiffness (C_B^{\mathrm{temp}} = 2). Consequently, the anisotropic tree-level speed of light on D_4 obeys the exact conservation law c_{\mathrm{tree},D_4}^2(\xi_s,\xi_t) = \frac{1}{2}(\frac{\xi_s}{\xi_t}+1) (half the \Z^4 slope \frac{1}{2} versus 1, with a strict non-collapse floor c_{\mathrm{tree},D_4}^2(0,1)=\frac{1}{2}>0 even when all spatial triangles are deleted), while preserving exact background-field gauge invariance H_{\mathrm{YM}}(\xi_s,\xi_t)d_0 = 0 for all (\xi_s,\xi_t)\in\R^2. Third (Theorem \ref{thm:static-isotropy}), decomposing the 4\mathrm{D} D_4 static-slice (k_0 = 0) Laplacian into its 3\mathrm{D} face-centered cubic (D_3) spatial roots and 6 temporal roots e_0\pm e_i, we prove that the -\frac{1}{6}\sum_{i=1}^3 k_i^4 quartic term of the temporal links cancels the +\frac{1}{6}\sum_{i=1}^3 k_i^4 octahedral anisotropy of the 3\mathrm{D} FCC sublattice identically; the leading directional anisotropy drops from \frac{1}{18}\|\mathbf{k}\|_2^2 on \Z^3 and -\frac{1}{36}\|\mathbf{k}\|_2^2 on 3\mathrm{D} FCC to O(\|\mathbf{k}\|_2^4) with exact global S^2 sextic extrema \frac{1}{360} along (1,0,0) and \frac{1}{240} along (1,1,0)/\sqrt{2}, yielding an exact extremal spread of \frac{1}{720}\|\mathbf{k}\|_2^4 (a 40\times smaller coefficient and two orders higher in lattice spacing than \Z^3).

## Full Text

MULTI-STEP BALABAN SCHUR–WOODBURY DETERMINANT TELESCOPING
AND ASYMPTOTIC-FREEDOM SCALING ON D4 →2D∗
4 →2D4, EXACT
ANISOTROPIC 4D D4 SPEED-OF-LIGHT CONSERVATION, AND TEMPORAL-LINK
CANCELLATION OF 3D FCC OCTAHEDRAL ANISOTROPY
LLUIS ERIKSSON
Abstract. We prove three self-contained exact theorems governing multiscale renormalization-group (RG)
blocking, anisotropic continuum restoration, and static-slice rotational isotropy for four-dimensional Eu-
clidean lattice Yang–Mills theory on the body-centered hypercubic (D4) lattice, accompanied by zero-float
rational/140-digit outward-rounded interval certification (24 rows across three tables) and a standalone
zero-axiom Lean 4.36.0 arithmetic certificate.
First (Theorem 2.1), for any K-step chain of Gaussian-
smeared Balaban blocking operators Qj : Cnj−1 →Cnj with weights κj > 0 acting on a Hermitian positive-
definite gauge-fixed Hessian H0 ≻0, we prove via block Schur–Woodbury factorization the exact K-step
effective-action telescoping identity 1
2 log det H0 = ∑K
j=1 Γ(j)
UV + 1
2 log det HK with Γ(j)
UV = 1
2 (log det(Hj−1 +
κjQ†
jQj) −nj log κj) and Hj = (κ−1
j
Inj + QjH−1
j−1Q†
j)−1 ≻0, in which nj log κj cancels identically in
background-field differences; pairing this with the
√
2-rescaling D4 →2D∗
4 →2D4 →4D∗
4 covolume tower
(2, 8, 32, 128) yields the universal one-loop SU(N) asymptotic-freedom shifts ∆√
2(g−2)/N = −
11
48π2 ln 2 per
√
2 step and −
11
24π2 ln 2 per b = 2 cycle. Second (Theorem 3.1), we prove that the 32 minimal equilateral
triangles per site of 4D D4 (128 per 4-site 2D∗
4 cell) partition into 8 purely spatial (32 per cell) and 24
temporal (96 per cell) triangles, yet the 1/4 spatial triangles carry exactly half of the tree-level magnetic
stiffness (Csp
B = 2) while the 3/4 temporal triangles carry 100% of the electric stiffness (Ctemp
E
= 4) and the
remaining half of the magnetic stiffness (Ctemp
B
= 2). Consequently, the anisotropic tree-level speed of light
on D4 obeys the exact conservation law c2
tree,D4(ξs, ξt) = 1
2 ( ξs
ξt + 1) (half the Z4 slope 1
2 versus 1, with a
strict non-collapse floor c2
tree,D4(0, 1) = 1
2 > 0 even when all spatial triangles are deleted), while preserv-
ing exact background-field gauge invariance HYM(ξs, ξt)d0 = 0 for all (ξs, ξt) ∈R2. Third (Theorem 4.1),
decomposing the 4D D4 static-slice (k0 = 0) Laplacian into its 3D face-centered cubic (D3) spatial roots
and 6 temporal roots e0 ± ei, we prove that the −1
6
∑3
i=1 k4
i quartic term of the temporal links cancels the
+ 1
6
∑3
i=1 k4
i octahedral anisotropy of the 3D FCC sublattice identically; the leading directional anisotropy
drops from
1
18 ∥k∥2
2 on Z3 and −1
36 ∥k∥2
2 on 3D FCC to O(∥k∥4
2) with exact global S2 sextic extrema
1
360
along (1, 0, 0) and
1
240 along (1, 1, 0)/
√
2, yielding an exact extremal spread of
1
720 ∥k∥4
2 (a 40× smaller
coeﬀicient and two orders higher in lattice spacing than Z3).
1. Introduction
In four-dimensional Euclidean lattice Yang–Mills theory [9], the body-centered hypercubic (D4) lattice [3,
4] combines exact O(a2) rotational isotropy with an alternating
√
2-scale Bravais coarsening tower D4 →
2D∗
4 →2D4 →4D∗
4. Implementing Balaban’s multiscale renormalization-group (RG) program [1, 2] on
D4—particularly with Osterwalder–Schrader (OS) reflection-positive blocking kernels that distinguish the
Euclidean time axis x0 from the three spatial axes—raises three concrete analytical questions:
(1) How does the one-loop effective action
1
2 log det H0 decompose algebraically across an arbitrary K-
step chain of Gaussian-smeared Balaban blocking steps (Q1, κ1), . . . , (QK, κK), and what are the exact
continuum one-loop asymptotic-freedom [5, 8] bare-coupling shifts per
√
2 step versus per b = 2 cycle?
(2) When an anisotropic bare action assigns independent weights ξs to purely spatial triangles and ξt to
temporal triangles (as required to tune the renormalized speed of light cren = 1 under time-asymmetric
2020 Mathematics Subject Classification. 81T25, 81T13, 81T17, 15A15.
Key words and phrases. Lattice Yang–Mills theory, D4 lattice, Balaban renormalization group, Schur–Woodbury telescoping,
asymptotic freedom, anisotropic lattice speed of light, rotational isotropy.
Independent Researcher, Östersund, Sweden. E-mail: editor@airr.science.
1
AIRR.SCIENCE  ·  ARR-2026-0HAB0CNTTX9TY816 v1  [Mathematical physics]  2 Dec 2026


2
LLUIS ERIKSSON
OS blocking, analogous to Karsch’s anisotropic Z4 couplings [7]), how does the tree-level speed of light
c2
tree,D4(ξs, ξt) depend on ξs/ξt?
(3) On a static (k0 = 0) three-dimensional slice of 4D D4, how does the 3D face-centered cubic (FCC / D3)
spatial sublattice—which by itself still suffers O(∥k∥2
2) octahedral anisotropy—achieve exact O(∥k∥4
2)
rotational isotropy, and what is the exact global extremal anisotropy coeﬀicient on S2?
Sections 2–4 prove exact, closed-form theorems answering all three questions. Section 5 summarizes the
scope and zero-float/Lean 4 verification artifacts certifying all 24 entries in Tables 1–3.
2. Multi-Step Balaban Schur–Woodbury Telescoping and Asymptotic Freedom
Let H0 ∈Cn0×n0 be a Hermitian positive-definite (H0 ≻0) gauge-fixed fine-lattice Hessian operator (for
instance, in a constant background gauge field B on a finite magnetic Bloch cell), and let Qj ∈Cnj×nj−1 (j =
1, . . . , K) be a sequence of linear blocking operators accompanied by positive Gaussian smearing parameters
κ1, . . . , κK > 0. Define recursively for j = 1, . . . , K:
Mj := Hj−1 + κjQ†
jQj,
Hj := κjInj −κ2
jQjM −1
j
Q†
j,
Γ(j)
UV := 1
2
log det Mj −nj log κj

.
(1)
Theorem 2.1 (Exact K-Step Balaban Schur–Woodbury Telescoping and
√
2-Scale AF Shifts).
(a) Positive definiteness and exact single-step factorization. For every j ∈{1, . . . , K}, both Mj ≻0 and
Hj ≻0, with the exact Woodbury representation
Hj =
κ−1
j Inj + QjH−1
j−1Q†
j
−1,
(2)
and the exact determinant identity
det Hj−1 = κ−nj
j
(det Mj) (det Hj).
(3)
(b) Exact K-step telescoping identity. For every integer K ≥1 and every positive sequence (κ1, . . . , κK),
Γﬁne := 1
2 log det H0 =
K
X
j=1
Γ(j)
UV + 1
2 log det HK.
(4)
In particular, comparing two background configurations H0(B) and H0(0) (with zero-momentum gauge
modes excluded, e.g. via twisted boundary conditions or an infrared cutoff, and even when the gauge-
covariant blocking operators Qj = Qj(B) depend on B, provided only the coarse dimensions nj and
weights κj are B-independent) cancels the constant terms −nj log κj identically at every step:
1
2 log det H0(B)
det H0(0) =
K
X
j=1
1
2 log det Mj(B)
det Mj(0) + 1
2 log det HK(B)
det HK(0) .
(5)
(c) Exact D4 →2D∗
4 →2D4 →4D∗
4 covolume tower and one-loop AF steps. Along the alternating
√
2-scale
four-dimensional coarsening tower D4 →2D∗
4 →2D4 →4D∗
4 (where D4 := {x ∈Z4 : P3
µ=0 xµ ∈2Z}
and D∗
4 = Z4 ∪(Z4 + ( 1
2, 1
2, 1
2, 1
2))), the unit-cell covolumes satisfy
Vol(R4/D4) = 2,
Vol(R4/2D∗
4) = 8,
Vol(R4/2D4) = 32,
Vol(R4/4D∗
4) = 128,
(6)
growing by exactly (
√
2)4 = 4 at each step. With the universal four-dimensional pure SU(N) one-loop
beta-function coeﬀicient β0 = 11N
48π2 (so µ d(g−2)
dµ
= 2β0), the universal continuum one-loop bare-coupling
shift per color across a length rescaling factor b > 1, ∆b(g−2)/N := −2(β0/N) ln b, takes the exact values
∆√
2(g−2)
N
= −11
48π2 ln 2,
∆2(g−2)
N
= −11
24π2 ln 2,
∆2
√
2(g−2)
N
= −11
16π2 ln 2
(7)
for 1, 2, and 3 steps of the D4 →2D∗
4 →2D4 →4D∗
4 tower.


BALABAN TELESCOPING, ANISOTROPIC D4 LIGHT SPEED, AND STATIC-SLICE ISOTROPY
3
Proof. Part (a). Proceed by induction on j. Assume Hj−1 ≻0. Since κj > 0 and Q†
jQj ⪰0, Mj = Hj−1 +
κjQ†
jQj ≻0 is invertible. Because H−1
j−1 ≻0, the matrix Wj := κ−1
j Inj + QjH−1
j−1Q†
j ≻0 is strictly positive
definite and hence invertible. Direct multiplication verifies the Sherman–Morrison–Woodbury identity [6]:
WjHj =
κ−1
j Inj + QjH−1
j−1Q†
j
κjInj −κ2
jQjM −1
j
Q†
j

= Inj + κjQjH−1
j−1
Mj −Hj−1 −κjQ†
jQj

M −1
j
Q†
j = Inj,
since Mj = Hj−1 + κjQ†
jQj (factoring H−1
j−1 on the left and M −1
j
on the right preserves non-commuting
matrix order). Thus Hj = W −1
j
≻0, proving (2). Next, consider the block Hermitian matrix
Mj :=

Hj−1 + κjQ†
jQj
−κjQ†
j
−κjQj
κjInj

=

Inj−1
−Q†
j
0
Inj
 
Hj−1
0
0
κjInj
 
Inj−1
0
−Qj
Inj

.
Taking determinants of the right-hand congruence gives det Mj = (det Hj−1) κnj
j . On the other hand, taking
the upper-left Schur complement of Mj = Hj−1 + κjQ†
jQj in Mj yields det Mj = (det Mj) det(κjInj −
κ2
jQjM −1
j
Q†
j) = (det Mj)(det Hj). Equating the two expressions gives (3).
Part (b). Taking 1
2 log of (3) gives 1
2 log det Hj−1 = Γ(j)
UV + 1
2 log det Hj for every j = 1, . . . , K. Summing
over j = 1, . . . , K telescopes identically to (4), and subtracting the B = 0 equation cancels −1
2nj log κj
term-by-term to yield (5).
Part (c). Since D4 has index 2 in Z4, Vol(R4/D4) = 2 and its dual lattice satisfies Vol(R4/D∗
4) = 1/2.
Scaling a 4D lattice by 2 multiplies covolumes by 24 = 16, yielding Vol(R4/2D∗
4) = 8, Vol(R4/2D4) = 32,
and Vol(R4/4D∗
4) = 16 · 8 = 128, proving (6). Finally, integrating µ d(g−2)
dµ
= 2β0 = 11N
24π2 from µ0 = a−1
ﬁne to
µ = (baﬁne)−1 gives ∆b(g−2)/N = −
11
24π2 ln b; evaluating at b ∈{
√
2, 2, 2
√
2} yields (7).
□
3. Exact Anisotropic 4D D4 Speed-of-Light Conservation
On D4 = {x ∈Z4 : P3
µ=0 xµ ∈2Z}, the 24 minimal nearest-neighbor vectors (roots Φ(D4) = {±eµ ± eν :
0 ≤µ < ν ≤3} of Euclidean length
√
2) split into 12 purely spatial roots (r0 = 0) and 12 temporal roots
(r0 = ±1). Minimal plaquettes are equilateral triangles ∆= (v0, v1, v2) of side
√
2 (area
√
3
2 ) with edge vectors
u = v1 −v0, v = v2 −v0 ∈Φ(D4) satisfying u · v = 1, and oriented area bivector Σµν(∆) := 1
2(uµvν −uνvµ).
Partition the set Psite of 32 minimal triangles per site of D4 into purely spatial triangles Psp (all three vertices
share the same x0-coordinate, i.e., u0 = v0 = 0) and temporal triangles Ptemp := Psite \ Psp.
Assign weights ξs ≥0 to spatial triangles and ξt > 0 to temporal triangles in the anisotropic Wilson
triangle action SYM(ξs, ξt) =
1
g2
0
P
∆w∆Re Tr(I −U∆), where w∆= ξs for ∆∈Psp and w∆= ξt for
∆∈Ptemp. In the small-field continuum expansion U∆= exp(ia2 P
µ<ν Σµν(∆)Fµν + O(a3)), expanding
Re Tr(I −U∆) = a4
2 Tr
(P
µ<ν Σµν(∆)Fµν)2
+ O(a5) gives the per-site action density
a4
2g2
0

CB(ξs, ξt)
X
1≤i<j≤3
Tr(F 2
ij) + CE(ξs, ξt)
3
X
i=1
Tr(F 2
0i)


(where spatial S3 cubic symmetry renders all spatial planes (ij) equivalent to (12) and all temporal planes
(0i) equivalent to (01) for every (ξs, ξt)), with tree-level magnetic and electric stiffness coeﬀicients
CB(ξs, ξt) :=
X
∆∈Psite
w∆Σ12(∆)2,
CE(ξs, ξt) :=
X
∆∈Psite
w∆Σ01(∆)2,
(8)
and anisotropic tree-level speed of light squared c2
tree,D4(ξs, ξt) := CB(ξs, ξt)/CE(ξs, ξt). In the component-
wise Bloch sector around A = 0, let d0(k) ∈C12 have entries (d0(k))r := eik·r −1 for r ∈Φ+(D4), and let
d1(k) ∈C32×12 be the triangle coboundary matrix with entries (d1(k))∆,r := P
e=(a,b)∈∂∆σe,r eik·ve (where
σe,r = +1, ve = a if b −a = r, and σe,r = −1, ve = b if b −a = −r), yielding the anisotropic quadratic Yang–
Mills Hessian HYM(ξs, ξt; k) := d1(k)† diag(w∆) d1(k) (whose O(k2) transverse-mode dispersion reproduces
the same ratio CB/CE).
Theorem 3.1 (Anisotropic 4D D4 32/96 Triangle Partition and Speed-of-Light Law).


4
LLUIS ERIKSSON
(a) Exact 8/24 per-site (32/96 per 2D∗
4 cell) triangle partition. Every site of D4 belongs to 96 minimal
equilateral triangles (24 purely spatial and 72 temporal), giving |Psp| = 8 purely spatial triangles and
|Ptemp| = 24 temporal triangles per site (32 spatial and 96 temporal triangles per 4-site 2D∗
4 coarse cell).
Every temporal triangle has edge x0-steps {+1, −1, 0} (one spatial edge and two temporal edges).
(b) Exact half–half magnetic stiffness conservation and tree-level speed of light. The spatial and temporal
stiffness contributions in (8) satisfy
CB(ξs, ξt) = 2ξs + 2ξt,
CE(ξs, ξt) = 4ξt
for all ξs ≥0, ξt > 0.
(9)
In particular, although spatial triangles comprise only 1/4 of all triangles, they carry exactly 1/2 of the
magnetic stiffness, while temporal triangles carry 100% of the electric stiffness and the remaining 1/2
of the magnetic stiffness. Consequently,
c2
tree,D4(ξs, ξt) = ξs + ξt
2ξt
= 1
2
ξs
ξt
+ 1

,
(10)
with isotropic sensitivity
∂c2
tree,D4
∂(ξs/ξt)


1
= 1
2 (exactly half the hypercubic Z4 value c2
tree,Z4 = ξs/ξt, slope 1),
and a strictly positive non-collapse floor c2
tree,D4(0, 1) = 1
2 > 0 even when all purely spatial triangles are
removed (versus c2
tree,Z4(0, 1) = 0).
(c) Exact anisotropic gauge invariance.
For every (ξs, ξt) ∈R2 and every Bloch momentum k ∈R4,
HYM(ξs, ξt; k) d0(k) = 0 identically.
Proof. Part (a).
Fix the origin 0 ∈D4.
For any root u ∈Φ(D4), a second root v ∈Φ(D4) forms an
equilateral triangle (0, u, v) if and only if u · v = 1. Writing u = s1eα + s2eβ (α < β, s1, s2 ∈{±1}), u · v = 1
holds iff v shares exactly one coordinate index and matching sign with u and chooses one of the two remaining
indices with either sign: there are 2·2·2 = 8 such roots v for each of the 24 choices of u. Dividing by 2 for the
unordered pair {u, v} gives 24·8/2 = 96 triangles incident on 0, and dividing by 3 vertices per triangle yields
96/3 = 32 triangles per site. A triangle (0, u, v) is purely spatial iff u, v ∈Φ(D3) = {±ei ±ej : 1 ≤i < j ≤3}
(12 roots). For each u ∈Φ(D3), only the single remaining spatial coordinate index can be paired with either
sign, giving 2 · 1 · 2 = 4 choices of v, hence 12 · 4/2 = 24 spatial triangles incident on 0 and 24/3 = 8 spatial
triangles per site. The remaining 96 −24 = 72 incident triangles (72/3 = 24 per site) are temporal; since
the three oriented edge vectors satisfy r1 + r2 + r3 = 0 with ra,0 ∈{−1, 0, 1} and not all zero, the multiset
{r1,0, r2,0, r3,0} must be {+1, −1, 0}. Multiplying (8, 24) by the 4 fine D4 sites per 2D∗
4 unit cell gives (32, 96).
Part (b). At isotropic coupling ξs = ξt = 1, every coordinate plane (µν) (0 ≤µ < ν ≤3) is equivalent
under S4 ⊂W(F4), so CE(1, 1) = CB(1, 1) =: Ciso. Summing Σµν(∆)2 over all 6 planes gives the squared
Euclidean area of each equilateral triangle: P
0≤µ<ν≤3 Σµν(∆)2 =
 √
3
2
2 = 3
4. Summing over all 32 triangles
per site yields 6 Ciso = 32 · 3
4 = 24, hence Ciso = 4. For electric fields F01, every purely spatial triangle has
u0 = v0 = 0 and thus Σ01(∆) =
1
2(u0v1 −u1v0) = 0; therefore Csp
E = 0 and CE(ξs, ξt) = ξtCiso = 4ξt.
For magnetic fields F12 on the 8 purely spatial triangles in 3D FCC, each spatial triangle has two edges of
the form s1e1 + s2e2, s1e1 + s3e3, or s2e2 + s3e3 sharing one index and matching sign; evaluating the (1, 2)
minor directly yields |Σ12(∆)| = 1
2|u1v2 −u2v1| = 1
2 for every single spatial triangle (equivalently, each FCC
triangle lies in a plane with unit normal
1
√
3(±1, ±1, ±1), projecting area
√
3
2 onto the (12)-plane with factor
1
√
3). Therefore Csp
B = 8 · ( 1
2)2 = 2, and by subtraction Ctemp
B
= Ciso −Csp
B = 4 −2 = 2. This proves (9), and
dividing CB by CE yields (10).
Part (c). Each row of the coboundary matrix d1(k) is dual to the closed oriented boundary 1-cycle ∂∆
of a single triangular 2-simplex ∆, so the cochain identity (d1(k)d0(k))∆= 0 holds row-by-row for every
triangle ∆and every k ∈R4. Consequently, weighting each row ∆by an arbitrary scalar w∆∈R preserves
HYM(ξs, ξt; k) d0(k) = d1(k)† diag(w∆) (d1(k)d0(k)) = 0.
□


BALABAN TELESCOPING, ANISOTROPIC D4 LIGHT SPEED, AND STATIC-SLICE ISOTROPY
5
4. Temporal-Link Cancellation of 3D FCC Octahedral Anisotropy
On a static three-dimensional momentum slice k = (0, k) = (0, k1, k2, k3) ∈R4, compare the normalized
discrete scalar Laplacians (each scaled so that b∆(k) = ∥k∥2
2 + O(∥k∥4
2) as k →0) on three lattices:
b∆Z3(k) :=
3
X
i=1
4 sin2 ki
2 ,
(11)
b∆D3(k) := 1
4
X
1≤i<j≤3

4 sin2 ki + kj
2
+ 4 sin2 ki −kj
2

,
(12)
b∆D4(0, k) := 1
6
X
r∈Φ+(D4)
4 sin2 k · r
2


k0=0
= 2
3
b∆D3(k) + 1
3
b∆Z3(k).
(13)
Here the convex decomposition (13) reflects the exact partition of the 12 positive roots Φ+(D4) into the 6
spatial FCC roots ei ±ej (1 ≤i < j ≤3, weight 4
6 = 2
3) and the 6 temporal roots e0 ±ei (i ∈{1, 2, 3}, whose
inner products with (0, k) equal ±ki, contributing 2b∆Z3(k)/6 = 1
3 b∆Z3(k)).
Theorem 4.1 (Temporal-Link Cancellation of 3D FCC Anisotropy and Global S2 Sextic Extrema). As
k →0 in R3, let ˆu := k/∥k∥2 ∈S2 and sp(ˆu) := P3
i=1 ˆup
i . Then:
(a) Quartic octahedral anisotropy on Z3 and 3D FCC (D3). The normalized Laplacians (11)–(12) satisfy
b∆Z3(k)
∥k∥2
2
= 1 −1
12 s4(ˆu) ∥k∥2
2 + O(∥k∥4
2),
(14)
b∆D3(k)
∥k∥2
2
= 1 +

−1
8 + 1
24 s4(ˆu)

∥k∥2
2 + O(∥k∥4
2),
(15)
yielding opposite-sign O(∥k∥2
2) global S2 extremal directional spreads (since s4(ˆu) ∈[ 1
3, 1] on S2, attained
at the body diagonal ˆu111 =
1
√
3(1, 1, 1) and coordinate axis ˆu100 = (1, 0, 0)):
δ2(Z3) := 1
12

1 −1
3

= 1
18,
δ2(D3) := −1
24

1 −1
3

= −1
36.
(16)
(b) Exact temporal-link cancellation on the 4D D4 static slice. In (13), the −1
3 · 1
12 = −1
36 quartic anisotropy
of the 6 temporal roots e0 ± ei cancels the + 2
3 ·
1
24 = + 1
36 octahedral anisotropy of the 6 spatial FCC
roots identically (equivalently + 1
6 −1
6 = 0 prior to dividing by 6), yielding
b∆D4(0, k)
∥k∥2
2
= 1 −1
12 ∥k∥2
2 + c6(ˆu) ∥k∥4
2 + O(∥k∥6
2),
c6(ˆu) := 5 s4(ˆu) −4 s6(ˆu)
360
.
(17)
(c) Exact global S2 sextic extrema and 40× extremal anisotropy reduction. On the unit sphere ˆu ∈S2, the
sextic anisotropy function c6(ˆu) satisfies the exact sharp two-sided bounds
1
360 = c6(ˆu100) ≤c6(ˆu) ≤c6(ˆu110) =
1
240,
c6(ˆu111) =
11
3240,
(18)
where ˆu110 =
1
√
2(1, 1, 0). Consequently, the global extremal O(∥k∥4
2) directional spread on the 4D D4
static slice is
δext
4 (D4) := c6(ˆu110) −c6(ˆu100) =
1
240 −
1
360 =
1
720 = 1
40 δ2(Z3),
(19)
while the (111)-versus-(100) spread is c6(ˆu111) −c6(ˆu100) =
1
1620 =
1
90 δ2(Z3).
Proof. Part (a).
Using 4 sin2(x/2) = x2 −x4
12 +
x6
360 + O(x8), (14) is immediate.
For b∆D3, expanding
(ki + kj)4 + (ki −kj)4 = 2(k4
i + 6k2
i k2
j + k4
j) and summing over the 3 pairs 1 ≤i < j ≤3 gives
X
1≤i<j≤3
(ki + kj)4 + (ki −kj)4
= 4
3
X
i=1
k4
i + 12
X
1≤i<j≤3
k2
i k2
j = 6∥k∥4
2 −2
3
X
i=1
k4
i ,


6
LLUIS ERIKSSON
ξs/ξt
c2
tree
0
0.5
1.0
1.5
2.0
0.5
1.0
1.5
2.0
Z4 : c2 = ξs/ξt
D4 :
1
2 ( ξs
ξt + 1)
floor (0, 1
2 )
isotropic (1, 1)
( 5
4 , 9
8 )
(a) Anisotropic speed of light
∥k∥2
spread
0.2
0.4
0.6
0.8
1.0
0.02
0.04
0.06
Z3 :
1
18 ∥k∥2
2
3D FCC : |δ2|∥k∥2
2 =
1
36 ∥k∥2
2
4D D4 :
1
720 ∥k∥4
2
(b) Static-slice spread magnitude
Figure 1. Quantitative summary of Theorems 3.1 and 4.1. (a) Anisotropic tree-level speed
of light squared c2
tree(ξs/ξt) on 4D D4 (solid blue, slope 1
2, non-collapse floor 1
2 at ξs = 0)
versus hypercubic Z4 (dashed gray, slope 1, collapsing to 0 at ξs = 0). (b) Leading static-
slice (k0 = 0) directional Laplacian anisotropy spread magnitude across ∥k∥2 ∈[0, 1]: Z3
( 1
18∥k∥2
2), 3D FCC (|δ2(D3)| ∥k∥2
2 =
1
36∥k∥2
2), and 4D D4 ( 1
720∥k∥4
2, with exact temporal-link
cancellation of O(∥k∥2
2) anisotropy).
using 2 P
i<j k2
i k2
j = ∥k∥4
2 −P
i k4
i . Multiplying by −
1
4·12 = −1
48 yields −1
8∥k∥4
2 +
1
24
P
i k4
i , proving (15).
Since s4(ˆu100) = 1 and s4(ˆu111) = 3 · ( 1
3)2 = 1
3, taking the difference at ˆu111 minus ˆu100 gives (16).
Part (b). Substituting (14) and (15) into (13), the quartic term is
2
3

−1
8 + 1
24 s4(ˆu)

+ 1
3

−1
12 s4(ˆu)

= −1
12 +
 1
36 −1
36

s4(ˆu) = −1
12,
so the O(∥k∥2
2) anisotropy vanishes identically. For the sextic term, using (a+b)6 +(a−b)6 = 2(a6 +15a4b2 +
15a2b4 + b6) gives
X
r∈Φ+(D4)
(k · r)6


k0=0 = 2
3
X
i=1
k6
i +
X
1≤i<j≤3
2k6
i + 2k6
j + 30k4
i k2
j + 30k2
i k4
j

= 6
3
X
i=1
k6
i + 30
X
i̸=j
k4
i k2
j.
Using P
i̸=j ˆu4
i ˆu2
j = (P
i ˆu4
i )(P
j ˆu2
j) −P
i ˆu6
i = s4(ˆu) −s6(ˆu) on S2 and dividing by 6 · 360 = 2160 yields
c6(ˆu) = 6s6(ˆu) + 30(s4(ˆu) −s6(ˆu))
2160
= 30s4(ˆu) −24s6(ˆu)
2160
= 5s4(ˆu) −4s6(ˆu)
360
,
proving (17).
Part (c). Set xi := ˆu2
i ≥0 (i = 1, 2, 3), so x1 + x2 + x3 = 1, s4 = P3
i=1 x2
i , and s6 = P3
i=1 x3
i , and define
P(x) := 5 P3
i=1 x2
i −4 P3
i=1 x3
i . Introducing the elementary symmetric polynomials e1 = x1 + x2 + x3 = 1,
e2 = x1x2 + x2x3 + x3x1 ∈[0, 1
3], and e3 = x1x2x3 ∈[0, 1
27], Newton’s identities give s4 = 1 −2e2 and
s6 = 1 −3e2 + 3e3, so
P(x) = 5(1 −2e2) −4(1 −3e2 + 3e3) = 1 + 2e2 −12e3.
(20)
Now both bounds follow in one line from (20):
• Lower bound P(x) ≥1: Since e1 = 1, e2 = (x1x2 + x2x3 + x3x1)(x1 + x2 + x3) ≥9e3 by AM–GM
(P
sym x2
1x2 ≥6e3, plus 3e3), so 2e2 −12e3 ≥(18 −12)e3 = 6e3 ≥0, with equality iff e2 = e3 = 0, i.e.,
ˆu = ±ei (ˆu100 up to symmetry), where c6 = 1/360.
• Upper bound P(x) ≤3
2: For any x1, x2, x3 ≥0 with x1 + x2 + x3 = 1, Schur’s degree-3 inequality gives
e3 ≥4e2−1
9
whenever e2 ≥1
4 (indeed, 9e3 −4e2 +1 = x1(x1 −x2)(x1 −x3)+x2(x2 −x1)(x2 −x3)+x3(x3 −
x1)(x3 −x2) ≥0 for all x1, x2, x3 ≥0 with P xi = 1!). Hence: if e2 ≤1
4, then 2e2 −12e3 ≤2e2 ≤1
2; if
e2 > 1
4, then 2e2 −12e3 ≤2e2 −4
3(4e2 −1) = 4
3 −10
3 e2 < 4
3 −10
12 = 1
2. Thus P(x) ≤3
2 everywhere on
the simplex, attained uniquely (up to permutations) at e2 = 1
4, e3 = 0, i.e., (x1, x2, x3) = ( 1
2, 1
2, 0) (ˆu110),
where c6 = 3/2
360 =
1
240.
Evaluating (20) at ˆu111 (e2 =
1
3, e3 =
1
27) gives P = 1 + 2
3 −12
27 =
11
9
and c6(ˆu111) =
11/9
360
=
11
3240,
establishing (18)–(19).
□


BALABAN TELESCOPING, ANISOTROPIC D4 LIGHT SPEED, AND STATIC-SLICE ISOTROPY
7
Table 1. Certified 12-digit outward-rounded enclosures for Theorem 2.1 (D4 →2D∗
4 →
2D4 →4D∗
4 covolume tower and universal one-loop AF shifts).
Quantity
Exact Expression
Certified Lower
Certified Upper
Fine D4 unit-cell covolume Vol(R4/D4)
2
2.000000000000
2.000000000000
Step-1 coarse covolume Vol(R4/2D∗
4)
8
8.000000000000
8.000000000000
Step-2 coarse covolume Vol(R4/2D4)
32
32.000000000000
32.000000000000
Step-3 coarse covolume Vol(R4/4D∗
4)
128
128.000000000000
128.000000000000
Universal 1-loop β0/N
11/(48π2)
0.023219437918
0.023219437919
Single
√
2-step AF shift ∆√
2(g−2)/N
−11 ln 2/(48π2)
−0.016094487928
−0.016094487927
Full b = 2 cycle AF shift ∆2(g−2)/N
−11 ln 2/(24π2)
−0.032188975855
−0.032188975854
Three-step 2
√
2 AF shift ∆2
√
2(g−2)/N
−11 ln 2/(16π2)
−0.048283463782
−0.048283463781
Table 2. Certified 12-digit outward-rounded enclosures for Theorem 3.1 (anisotropic 4D
D4 32/96 triangle partition and tree-level speed-of-light law).
Quantity
Exact Expression
Certified Lower
Certified Upper
Spatial triangles per 2D∗
4 cell
32
32.000000000000
32.000000000000
Temporal triangles per 2D∗
4 cell
96
96.000000000000
96.000000000000
Spatial-triangle magnetic stiffness Csp
B
2
2.000000000000
2.000000000000
Temporal-triangle magnetic stiffness Ctemp
B
2
2.000000000000
2.000000000000
Temporal-triangle electric stiffness Ctemp
E
4
4.000000000000
4.000000000000
Anisotropic light-speed slope ∂c2/∂(ξs/ξt)
1/2
0.500000000000
0.500000000000
Non-collapse floor c2
tree,D4(0, 1)
1/2
0.500000000000
0.500000000000
Anisotropic light speed c2
tree,D4( 5
4, 1)
9/8
1.125000000000
1.125000000000
5. Scope, Zero-Float Verification, and Lean 4 Arithmetic Certificate
Remark 5.1 (Scope). Theorems 2.1–4.1 establish exact linear-algebraic blocking laws, tree-level anisotropic
speed-of-light conservation, and static-slice dispersion isotropy laws for 4D D4 lattice gauge theory. Specif-
ically, Theorem 2.1(c) evaluates the universal continuum one-loop β0 across the D4 covolume scaling steps
rather than computing a discrete lattice Hessian determinant, and Theorem 4.1 applies to the isotropic D4
Laplacian root weights ( 2
3 spatial, 1
3 temporal; anisotropic couplings ξs̸ = ξt generally perturb that balance).
These results do not constitute a proof of the interacting 4D continuum Yang–Mills mass gap; rather, they
furnish exact structural benchmarks for multi-step Balaban RG flows and anisotropic OS-RP continuum
restoration.
All 24 certified entries in Tables 1–3 are directly verifiable from the closed-form formulas proved in
Sections 2–4.
In the companion archival package (record ARR-2026-0HAB0CNTTX9TY816), they are additionally
reproduced by the zero-float script certify_d4_telescoping_aniso_x0.py (0 float literals, 0 float() calls, exact
fractions.Fraction and 140-digit mpmath.iv outward rounding, JSON digest d92624770c2c8e53), indepen-
dently cross-checked by the 4/4 pytest suite test_d4_telescoping_aniso_x0.py (including random K = 3 com-
plex HPD Schur–Woodbury telescoping, explicit 32-triangle D4 Bloch-space stiffness and gauge-invariance
checks, and 5000-direction S2 extrema trials), and accompanied by the standalone zero-import, zero-axiom
Lean 4.36.0 file D4TelescopingAnisoX0Certs.lean, which certifies by pure Nat kernel reduction (rfl) the finite ratio-
nal and integer arithmetic cores of Theorems 2.1–4.1.
6. Conclusion
We have established three exact structural laws for four-dimensional D4 lattice gauge theory. First, Bal-
aban’s Gaussian-smeared block-spin step obeys an exact K-step Schur–Woodbury determinant telescoping
identity in which smearing constants −nj log κj cancel identically in background-field differences, matching
the
√
2-scale D4 →2D∗
4 →2D4 →4D∗
4 covolume tower (2, 8, 32, 128) and universal one-loop asymptotic-
freedom steps −
11
48π2 ln 2 per
√
2 step. Second, the 8/24 per-site (32/96 per 2D∗
4 cell) spatial-vs.-temporal
triangle partition distributes magnetic stiffness equally (2 + 2 = 4) while concentrating electric stiffness (4)


8
LLUIS ERIKSSON
Table 3. Certified 12-digit outward-rounded enclosures for Theorem 4.1 (static-slice k0 = 0
temporal-link cancellation and global S2 sextic extrema).
Quantity
Exact Expression
Certified Lower
Certified Upper
3D Z3 O(∥k∥2
2) anisotropy spread δ2(Z3)
1/18
0.055555555555
0.055555555556
3D FCC (D3) O(∥k∥2
2) spread δ2(D3)
−1/36
−0.027777777778
−0.027777777777
4D D4 static-slice O(∥k∥2
2) anisotropy
0
0.000000000000
0.000000000000
4D D4 sextic coeff. c6(ˆu100) (global min)
1/360
0.002777777777
0.002777777778
4D D4 sextic coeff. c6(ˆu111)
11/3240
0.003395061728
0.003395061729
4D D4 sextic coeff. c6(ˆu110) (global max)
1/240
0.004166666666
0.004166666667
Global extremal O(∥k∥4
2) spread δext
4
(D4)
1/720
0.001388888888
0.001388888889
Extremal anisotropy ratio δ2(Z3)/δext
4
(D4)
40
40.000000000000
40.000000000000
purely on temporal triangles, yielding the exact speed-of-light conservation law c2
tree,D4(ξs, ξt) = 1
2( ξs
ξt + 1)
with half the hypercubic Z4 sensitivity and a strict non-collapse floor 1
2. Third, on a static k0 = 0 slice,
the six temporal roots of 4D D4 cancel the O(∥k∥2
2) octahedral anisotropy of the 3D FCC spatial sublattice
identically, reducing the leading directional anisotropy to an exact global S2 sextic spread
1
720∥k∥4
2 (40×
smaller in coeﬀicient and two orders higher in lattice spacing than Z3).
References
1. Tadeusz Balaban, Propagators and renormalization transformations for lattice gauge theories. I, Communications in Math-
ematical Physics 95 (1984), no. 1, 17–40.
2.
, Large field renormalization. II. Localization, exponentiation, and bounds for the R operation, Communications in
Mathematical Physics 122 (1989), no. 3, 355–392.
3. William Celmaster, Gauge theories on the body-centered hypercubic lattice, Physical Review D 26 (1982), no. 10, 2955–2960.
4. John H. Conway and Neil J. A. Sloane, Sphere packings, lattices and groups, 3rd ed., Springer, New York, 1999.
5. David J. Gross and Frank Wilczek, Ultraviolet behavior of non-Abelian gauge theories, Physical Review Letters 30 (1973),
no. 26, 1343–1346.
6. Roger A. Horn and Charles R. Johnson, Matrix analysis, 2nd ed., Cambridge University Press, Cambridge, 2013.
7. Frithjof Karsch, SU(n) gauge theory couplings on asymmetric lattices, Nuclear Physics B 205 (1982), no. 2, 285–300.
8. H. David Politzer, Reliable perturbative results for strong interactions?, Physical Review Letters 30 (1973), no. 26, 1346–1349.
9. Kenneth G. Wilson, Confinement of quarks, Physical Review D 10 (1974), no. 8, 2445–2459.

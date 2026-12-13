# Exact Walled-Brauer B_{3,1}(d) Classification of Choi-Splitting NPT Bound Entanglement: Sharp Barrier d_min=8, Universal All-d>=8 Witness, Theta(sqrt(d)) Depth Scaling, and the d=4 Separable-Mixture Gap

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-2FJGZDVQCK8V4BD3/](https://airr.science/papers/ARR-2026-2FJGZDVQCK8V4BD3/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-2FJGZDVQCK8V4BD3/ARR-2026-2FJGZDVQCK8V4BD3-v2.pdf](https://airr.science/papers/ARR-2026-2FJGZDVQCK8V4BD3/ARR-2026-2FJGZDVQCK8V4BD3-v2.pdf)
- **AIRR Identifier:** `ARR-2026-2FJGZDVQCK8V4BD3` (`v2`) · **Date:** `2026-12-10` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics
- **Keywords:** Mathematical physics
- **AIRR-RATING-1.4 Screening:** 6.90/10 (6★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20262fjgzdvqck8v4bd3.v2](https://n2t.net/ark:/77985/a1arr20262fjgzdvqck8v4bd3.v2)

## How to Cite

> Lluis Eriksson (2026). Exact Walled-Brauer B_{3,1}(d) Classification of Choi-Splitting NPT Bound Entanglement: Sharp Barrier d_min=8, Universal All-d>=8 Witness, Theta(sqrt(d)) Depth Scaling, and the d=4 Separable-Mixture Gap. AIRR.SCIENCE, ARR-2026-2FJGZDVQCK8V4BD3 (v2). https://airr.science/papers/ARR-2026-2FJGZDVQCK8V4BD3/

```bibtex
@article{arr_2026_2fjgzdvqck8v4bd3,
  author  = {Lluis Eriksson},
  title   = {{Exact Walled-Brauer B_{3,1}(d) Classification of Choi-Splitting NPT Bound Entanglement: Sharp Barrier d_min=8, Universal All-d>=8 Witness, Theta(sqrt(d)) Depth Scaling, and the d=4 Separable-Mixture Gap}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-2FJGZDVQCK8V4BD3 (v2)},
  url     = {https://airr.science/papers/ARR-2026-2FJGZDVQCK8V4BD3/},
}
```

## Abstract

Upgrades ARR-2026-2FJGZDVQCK8V4BD3 v1 to a standalone, zero-import, universally quantified Lean 4.36.0 mechanization (lean/WalledBrauerNPTBoundEntanglement.lean, 50/50 audited public theorems, 0 sorry, 0 warnings under -DwarningAsError=true, 0 custom axioms) paired with an exact-Z/Q stdlib-only Python verifier (src/verify_walled_brauer_exact.py, pytest -W error).

## Full Text

Exact Walled-Brauer B3,1(d) Classification of Choi-Splitting NPT
Bound Entanglement: Sharp Barrier dmin = 8, Universal All-d ≥8
Witness, Θ(
√
d) Depth Scaling, and the d = 4 Separable-Mixture
Gap
Lluis Eriksson
Independent Researcher, Östersund, Sweden
editor@airr.science
December 9, 2026
Abstract
We present a complete, self-contained algebraic classification and machine-checked for-
malization of the U(d)-covariant Choi-splitting semidefinite programming (SDP) method for
bound entanglement with negative partial transpose (NPT), originally introduced by Faisal
(arXiv:2611.34921v1) to exhibit a single NPT bound-entangled Werner state at d = 8. Rather
than relying on an external unrefereed proof of the LOCC-to-SDP undistillability implication,
we establish the entire chain from first principles and settle four structural questions with 46
standalone zero-import Lean 4.36.0 theorems (0 sorry, 0 native_decide, 0 custom axioms;
standard Lean 4 core axioms only), 18 exact zero-float Z/Q certificates, and 27 automated tests:
1. Self-contained undistillability bridge and exact B3,1(d) reduction: We prove directly
from first principles that any single-tensor product channel C = L ⊗M whose Choi operator
J admits a Hermitian Q satisfying conditions (2a)–(2d) yields an n-copy undistillable state
ρ ∝C(|u⟩⟨u|) with Bell-fidelity ceiling Fn(ρ) ≤1+
√
2
4
< 1 for all n ≥1 (ED(ρ) = 0). Using
U(d)-twirling onto the walled-Brauer algebra B3,1(d), we prove that the complex-Hermitian
subspace has real dimension 24 = 10+2·7 = 12 +12 +22 +32 +32, that entrywise conjugation
symmetrization Q 7→1
2(Q + Q) reduces feasibility losslessly to the 17-real-dimensional real-
symmetric subspace S(B3,1(d)), and that all four U(d)-covariant product pairings and both CP
sign branches reduce to the canonical channel (L, M) = (aL Tr(·)I +bL(·)T , aM Tr(·)I +bM id)
with bL < 0 < bM. We verify the 5-irrep rational Gram-basis algebra homomorphism across
all 24 × 24 = 576 diagram pairs and all 552 non-zero physical commutant elements at d = 3
(rank 23, sign absent by pigeonhole) and all 576 at d = 4 (faithful rank 24).
2. Sharp universal dimensional barrier dmin = 8: Nine exact integer continuum dual Farkas
certificates across all five low dimensions d ∈{3, 4, 5, 6, 7}—all five fully mechanized in Lean 4
with strict Bernstein quadratic negativity Q(i)
dual(α) < 0 and strict affine ∆-slope negativity
gi(α) < 0 (covering the aM = 0 boundary ray)—prove that no U(d)-covariant product map
admits a Choi-splitting witness for any d ≤7.
3. Universal constant-map all-d ≥8 quadratic witness: A single explicit d-independent
map pair (L, M) = (5 Tr(·)I−3(·)T , Tr(·)I+2 id) and quadratic polynomial family Quniv(d) =
1
20d2
P23
k=0 mk(d)Bk certifies NPT bound entanglement for every integer d ≥8 simultaneously
with (−βd) · d =
6d
5d+7 ∈[ 48
47, 6
5), all 10 condition-(2d) polynomials identically zero, and all 28
Sylvester minors strictly positive in Z>0[d −8].
4. Proved all-d ≥8 Θ(
√
d) NPT depth scaling and rational ladder: Moving beyond
constant-depth saturation, we prove unconditionally for every integer d ≥8 both an explicit
all-d Ω(
√
d) primal witness family Q√
d(
√
d) achieving (−βd) · d =
6d
√
d
15d+9
√
d−10 > 2
5
√
d −
6
25 (all 28 Sylvester minors in Z>0[5
√
d −14]) and a single closed-form all-d O(
√
d) dual
certificate Yub(
√
d) proving (−βd) · d < min
√
d, 11
20
√
d + 3
2,
51
100
√
d + 2

for every feasible
product map and every d ≥8.
Together these establish the exact asymptotic window
2
5 ≤lim infd→∞(−β∗(d))
√
d ≤lim supd→∞(−β∗(d))
√
d ≤
51
100, complemented by a machine-
checked verification of Faisal’s d = 8 witness (β = −3/23), a +33.99% deepening at d = 8
ARR-2026-2FJGZDVQCK8V4BD3 · v2 · arr:version:f57f6a0a-8a2e-4ff3-b1fd-be00613185a3 · Page 1
AIRR.SCIENCE  ·  ARR-2026-2FJGZDVQCK8V4BD3 v2  [Mathematical physics]  9 Dec 2026


ARR-2026-2FJGZDVQCK8V4BD3 (v2)
Walled-Brauer B3,1(d) Choi-Splitting Classification
to (−β) · 8 = 1980/1871, and a 6-rung rational dyadic ladder up to d = 256 reaching
(−β) · 256 = 179712/26615.
5. The d = 4 rank-2 separable-mixture gap: An exact d = 4 rank-2 separable map
C = 1
2(P map
+
⊗M1 + P map
−
⊗M2) satisfies all four Choi-splitting conditions (2a)–(2d) at
(−β) · 4 = 101/100 > 1 with non-factorizability determinant p0p3 −p1p2 = −5,358,237 ̸= 0,
proving that single-tensor adjoint factorization in Lemma 2.2 is the exact structural obstruction
separating d = 4 from dmin = 8.
Keywords: NPT bound entanglement; Werner states; walled-Brauer algebra B3,1(d); Choi-splitting
SDP; Farkas duality; asymptotic Θ(
√
d) scaling; Lean 4 formalization.
1
Introduction and Overview of Results
The existence of bound-entangled quantum states with negative partial transpose (NPT)—states ρ
on Cd⊗Cd whose partial transpose ρΓ has a negative eigenvalue [9] yet whose distillable entanglement
vanishes, ED(ρ) = 0—has stood for nearly three decades as one of the central open problems of
quantum information theory [6, 2, 3, 10, 12, 8]. Because every bipartite NPT state can be twirled
under U ⊗U into an NPT Werner state [13]
ρW (β) = I + βF
d2 + dβ ,
−1
2 ≤β < −1
d,
(1)
(where F is the swap operator on Cd⊗Cd, the NPT threshold is (−β)·d > 1, and 1-copy undistillability
holds for β ≥−1/2), the NPT bound-entanglement problem reduces completely to deciding whether
any Werner state in the window β ∈[−1/2, −1/d) has ED(ρW (β)) = 0.
In a recent preprint, Faisal [4] introduced a remarkable Choi-splitting semidefinite criterion: if a
single-tensor product completely positive (CP) map C = L ⊗M prepares ρ ∝C(|u⟩⟨u|) from the
unnormalized maximally entangled vector |u⟩= Pd−1
i=0 |ii⟩and its Choi operator J = ΦC admits a
Hermitian operator Q satisfying
J + Q ⪰0,
(2a)
J −Q ⪰0,
(2b)
QΓin ⪰0,
(2c)
(J −Q)(|u⟩⊗Iout) = 0,
(2d)
then every n-copy LOCC protocol acting on ρ⊗n has singlet fidelity bounded away from 1, forcing
ED(ρ) = 0. Faisal constructed a single numerical-to-rational witness at local dimension d = 8 with
β = −3/23 ((−β) · 8 = 24/23 ≈1.0435).
Faisal’s construction immediately raises four fundamental mathematical questions, alongside a
critical verification requirement:
(i) Self-containedness and algebraic structure: Can the entire LOCC-to-SDP implication (2)
⇒ED(ρ) = 0 be proved completely from first principles without citing an unrefereed preprint,
and what is the exact finite-dimensional symmetry reduction of (2) under U(d)-covariance?
(ii) Minimal dimension: Is d = 8 an artifact of Faisal’s search, or is dmin = 8 a sharp universal
barrier below which no U(d)-covariant product map L ⊗M admits a Choi-splitting NPT
witness?
(iii) All-d existence and asymptotic NPT depth: Does Choi-splitting NPT bound entanglement
persist for every integer d ≥8, and what is the exact asymptotic scaling of the maximum
certifiable normalized NPT depth (−β∗(d)) · d as d →∞?
(iv) Why product maps? If one relaxes C = L ⊗M to a general U(d)-covariant separable CP map
C = P
r Lr ⊗Mr, can (2) already be solved at d < 8, and what exact step of the undistillability
proof breaks?
2


ARR-2026-2FJGZDVQCK8V4BD3 (v2)
Walled-Brauer B3,1(d) Choi-Splitting Classification
This paper settles all four questions with complete, self-contained proofs and machine-checked
constructive certificates. Table 1 summarizes all headline results and their Lean 4.36.0 and exact-Z/Q
Python counterparts.
Table
1:
Summary
of
main
theorems
proved
in
this
paper,
exact
parameters,
and machine-checked verification artifacts (lean/WalledBrauerNPTBoundEntanglement.lean,
src/verify_walled_brauer_exact.py).
Result
Mathematical Statement
Lean 4.36.0
Python Cert
LOCC →SDP bridge (Thms. 2.1–2.3)
Single-tensor C = L ⊗M + (2a)–(2d) ⇒Fn ≤1+
√
2
4
< 1
thm11–thm13
C16
B3,1(d) reduction (Thm. 2.6, Lem. 2.5)
24-dim Herm.
1
2 (Q+Q)
−−−−−→17-dim real sym., 576-pair hom.
thm06–thm20
C15, C16
Sharp barrier dmin = 8 (Thm. 3.2)
Infeasible ∀U(d)-cov. L ⊗M, ∀d ∈{3, 4, 5, 6, 7} (9 certs)
thm21–thm28
C09–C13
Universal all-d ≥8 (Thm. 4.1)
Constant maps, (−βd) · d =
6d
5d+7 ∈[ 48
47, 6
5), 28 minors
thm29–thm33
C03, C04
All-d Ω(
√
d) lower bound (Thm. 5.1(1))
Q√
d(
√
d): (−βd) · d =
6d
√
d
15d+9
√
d−10 > 2
5
√
d −
6
25
thm34–thm37
C17
All-d O(
√
d) upper bound (Thm. 5.1(2))
Yub(
√
d): (−βd) · d < min√
d,
51
100
√
d + 2
thm38–thm41
C18
d = 8 sharpening & ladder (Prop. 5.4)
Faisal 24
23; Sharp 1980
1871 (+33.99%); d = 256:
179712
26615
thm42–thm44
C01,C02,C05–C08
d = 4 separable gap (Thm. 6.1)
C = 1
2(P map
+
⊗M1 + P map
−
⊗M2), 101
100, det = −5,358,237
thm45–thm46
C14
2
Self-Contained Undistillability Proof and Exact B3,1(d) Reduction
We first make the entire Choi-splitting undistillability implication completely self-contained (Sec-
tion 2.1), then classify all U(d)-covariant product maps (Section 2.2), and finally derive the
exact 5-irrep walled-Brauer B3,1(d) reduction including the exact 24-dimensional Hermitian to
17-dimensional real-symmetric conjugation symmetrization (Section 2.3).
2.1
Self-Contained Proof of the LOCC-to-SDP Undistillability Bridge
Let HA0 ∼= HB0 ∼= HA1 ∼= HB1 ∼= Cd, with input space Hin = HA0 ⊗HB0 and output space Hout =
HA1 ⊗HB1. For a linear map C : L(Hin) →L(Hout), its Choi matrix is J = Pd−1
a,b,a′,b′=0 |ab⟩⟨a′b′| ⊗
C(|ab⟩⟨a′b′|) ∈L(Hin ⊗Hout), so that C(X) = Trin[(XT ⊗Iout)J] for every X ∈L(Hin). Note that
|u⟩= Pd−1
i=0 |ii⟩∈Hin is real in the computational basis, so (|u⟩⟨u|)T = |u⟩⟨u| and C(|u⟩⟨u|) =
Trin[(|u⟩⟨u| ⊗Iout)J]. Let Γin denote the partial transpose on Hin (keeping Hout fixed).
The following three results give a complete, self-contained proof of the Choi-splitting undistilla-
bility criterion originating in Faisal [4].
Theorem 2.1 (Tensor-power closure and reverse-block positivity). Suppose J ⪰0 is the Choi
matrix of a CP map C : L(Hin) →L(Hout), and Q = Q† ∈L(Hin ⊗Hout) satisfies (2a)–(2d). For
every integer n ≥1, let Cn = C⊗n, Jn = J⊗n, Qn = Q⊗n, and |U⟩= |u⟩⊗n ∈H⊗n
in . Then:
(1) Jn + Qn ⪰0, Jn −Qn ⪰0, QΓin
n
⪰0, and (Jn −Qn)(|U⟩⊗I⊗n
out) = 0.
(2) For every pair of vectors |v⟩, |w⟩∈H⊗n
in
satisfying |v⟩+ |w⟩= |U⟩, the 2 × 2 block operator on
C2 ⊗H⊗n
out given by
Ωv,w :=
 
Cn(|v⟩⟨v|T )
Cn(|v⟩⟨w|T )
Cn(|w⟩⟨v|T )
Cn(|w⟩⟨w|T )
!
(3)
is positive semidefinite. Equivalently, for every vector |z⟩∈H⊗n
in ,
 
Cn(|U⟩⟨U|)
Cn(|U⟩⟨z|T )
Cn(|z⟩⟨U|T )
Cn(|z⟩⟨z|T )
!
⪰0.
(4)
Proof. (1) Expanding the product Nn
r=1(J + εrQ) over all ε = (ε1, . . . , εn) ∈{+1, −1}n and
summing separately over even-parity (Q
r εr = +1) and odd-parity (Q
r εr = −1) sign strings (each
3


ARR-2026-2FJGZDVQCK8V4BD3 (v2)
Walled-Brauer B3,1(d) Choi-Splitting Classification
of cardinality 2n−1, verified in Lean 4 thm13) cancels all cross terms with Q
r εr ̸= ±1, yielding the
exact identities
Jn + Qn =
1
2n−1
X
Q
r εr=+1
n
O
r=1
(J + εrQ) ⪰0,
Jn −Qn =
1
2n−1
X
Q
r εr=−1
n
O
r=1
(J + εrQ) ⪰0,
since every summand is a tensor product of PSD operators by (2a)–(2b).
Moreover, QΓin
n
=
(QΓin)⊗n ⪰0 by (2c).
For (2d), writing Jn −Qn = Pn
r=1 J⊗(r−1) ⊗(J −Q) ⊗Q⊗(n−r) gives
(Jn −Qn)(|U⟩⊗I⊗n
out) = 0 term by term from (J −Q)(|u⟩⊗Iout) = 0.
(2) For any |a⟩, |b⟩∈H⊗n
in , let ⟨a|X|b⟩in := Trin[(|b⟩⟨a| ⊗I⊗n
out)X] ∈L(H⊗n
out) denote the partial
matrix element in the computational basis, so that Cn((|a⟩⟨b|)T ) = Trin[(|a⟩⟨b|⊗I⊗n
out)Jn] = ⟨b|Jn|a⟩in.
Define the partial matrix elements for any |v⟩+ |w⟩= |U⟩:
R :=
 
⟨v|Qn|v⟩in
⟨w|Qn|v⟩in
⟨v|Qn|w⟩in
⟨w|Qn|w⟩in
!
.
Because QΓin
n
⪰0, for every vector |ϕ⟩= |ϕ0⟩⊕|ϕ1⟩∈C2 ⊗H⊗n
out we have
⟨ϕ|R|ϕ⟩=

(|¯v⟩⊗|ϕ0⟩+ | ¯w⟩⊗|ϕ1⟩)


 QΓin
n


(|¯v⟩⊗|ϕ0⟩+ | ¯w⟩⊗|ϕ1⟩)
 ≥0,
using ⟨a|Qn|b⟩in = ⟨¯b|QΓin
n |¯a⟩in. Hence R ⪰0. Next, because (Jn −Qn)(|U⟩⊗I⊗n
out) = 0 and Jn −Qn
is Hermitian, we also have (⟨U| ⊗I⊗n
out)(Jn −Qn) = 0. Substituting |w⟩= |U⟩−|v⟩therefore gives
⟨v|(Jn −Qn)|w⟩in = ⟨w|(Jn −Qn)|v⟩in = −∆,
⟨w|(Jn −Qn)|w⟩in = ∆,
where ∆:= ⟨v|(Jn −Qn)|v⟩in ⪰0 by Jn −Qn ⪰0. Adding the manifestly PSD block matrix

∆−∆
−∆∆

=

I
−I

∆( I −I ) ⪰0 to R ⪰0 cancels Qn in every entry and produces
R +
 
∆
−∆
−∆
∆
!
=
 
⟨v|Jn|v⟩in
⟨w|Jn|v⟩in
⟨v|Jn|w⟩in
⟨w|Jn|w⟩in
!
⪰0.
Notice the off-diagonal swap (v, w) ↔(w, v) relative to standard CP positivity: since Cn((|a⟩⟨b|)T ) =
⟨b|Jn|a⟩in, the matrix above equals Ωv,w in (3) directly. Finally, conjugating Ωv,w by T =

I
I
I −I

and setting |z⟩= |v⟩−|w⟩(so |v⟩= 1
2(|U⟩+ |z⟩) and |w⟩= 1
2(|U⟩−|z⟩), which ranges over all of
H⊗n
in ) yields
TΩv,wT † =
 
Cn(|U⟩⟨U|)
Cn(|U⟩⟨z|T )
Cn(|z⟩⟨U|T )
Cn(|z⟩⟨z|T )
!
⪰0,
proving (4) identically.
Note that Theorem 2.1 holds for every CP map C satisfying (2a)–(2d) (including separable
mixtures!). The next lemma is the exact place where single-tensor product factorization C = L ⊗M
enters decisively.
Lemma 2.2 (Single-tensor adjoint factorization and universal coherence bound). Suppose in
addition to Theorem 2.1 that C = L ⊗M is a single-tensor product CP map between Alice and
Bob (L : L(HA0) →L(HA1), M : L(HB0) →L(HB1)), and let σn := Cn(|U⟩⟨U|) = (C(|u⟩⟨u|))⊗n.
Let Λ : L(H⊗n
A1 ⊗H⊗n
B1 ) →L(C2 ⊗C2) be any separable CP map (in particular, any n-copy LOCC
protocol) producing a two-qubit operator τ = Λ(σn) of the form Λ(X) = P
α(Aα ⊗Bα)X(Aα ⊗Bα)†.
Write the four computational-basis diagonal populations of τ as pij := ⟨ij|τ|ij⟩≥0 (i, j ∈{0, 1})
and the Bell-coherence off-diagonal entry as k := |⟨00|τ|11⟩|. Then
k ≤(p00 p01 p10 p11)1/4.
(5)
4


ARR-2026-2FJGZDVQCK8V4BD3 (v2)
Walled-Brauer B3,1(d) Choi-Splitting Classification
Proof. By linearity and the triangle inequality across Kraus branches α (and applying Hölder’s
inequality P
α(aαbαcαdα)1/4 ≤(P
α aα)1/4(P
α bα)1/4(P
α cα)1/4(P
α dα)1/4), it suffices to prove (5)
for a single separable Kraus branch A⊗B : H⊗n
A1 ⊗H⊗n
B1 →C2 ⊗C2. Write A = |0⟩⟨α0|+|1⟩⟨α1| and
B = |0⟩⟨β0|+|1⟩⟨β1|, and define the rank-1 PSD operators Xi := |αi⟩⟨αi| on H⊗n
A1 and Yj := |βj⟩⟨βj|
on H⊗n
B1 . Then pij = Tr[σn(Xi ⊗Yj)] = ⟨U|C†
n(Xi ⊗Yj)|U⟩and k = |⟨α0β0|σn|α1β1⟩|.
Because Cn = L⊗n⊗M⊗n is a single-tensor product across the Alice–Bob cut, its Hilbert–Schmidt
adjoint factorizes cleanly:
C†
n(Xi ⊗Yj) = Ei ⊗Fj,
Ei := (L†)⊗n(Xi) ⪰0,
Fj := (M†)⊗n(Yj) ⪰0.
(6)
For any pair of vectors |z1⟩, |z2⟩∈H⊗n
in
satisfying |z1⟩+ |z2⟩= |U⟩, split σn = Cn(|U⟩⟨U|) =
Cn(|z1⟩⟨U|) + Cn(|z2⟩⟨U|). For the first term, apply the reverse-block inequality (4) with z = ¯z1
(noting (|U⟩⟨¯z1|)T = |z1⟩⟨U| directly since |U⟩is real, so Cn(|z1⟩⟨U|) = Cn((|U⟩⟨¯z1|)T )) evaluated
against the product vector |α0β0⟩⊕|α1β1⟩:
|⟨α0β0|Cn(|z1⟩⟨U|)|α1β1⟩| ≤
q
⟨α0β0|Cn(|U⟩⟨U|)|α0β0⟩· ⟨α1β1|Cn(|¯z1⟩⟨¯z1|T )|α1β1⟩
=
q
p00 · ⟨z1|(E1 ⊗F1)|z1⟩,
since Tr[Cn(|¯z1⟩⟨¯z1|T )(X1 ⊗Y1)] = ⟨z1|C†
n(X1 ⊗Y1)|z1⟩= ⟨z1|E1 ⊗F1|z1⟩(as E1 ⊗F1 is Hermitian).
For the second term, standard complete positivity of Cn gives
 Cn(|z2⟩⟨z2|) Cn(|z2⟩⟨U|)
Cn(|U⟩⟨z2|) Cn(|U⟩⟨U|)

⪰0, whence
evaluating against |α0β0⟩⊕|α1β1⟩gives
|⟨α0β0|Cn(|z2⟩⟨U|)|α1β1⟩| ≤
q
⟨α0β0|Cn(|z2⟩⟨z2|)|α0β0⟩· ⟨α1β1|Cn(|U⟩⟨U|)|α1β1⟩
=
q
⟨z2|(E0 ⊗F0)|z2⟩· p11.
Now fix any ε > 0 and any gauge parameter c > 0. Define the strictly positive operator Eε :=
E0 + E1 + 2εI ≻0 on H⊗n
A0 and the commuting contraction Mε := E−1/2
ε
(E0 + εI)E−1/2
ε
∈(0, I), so
that I−Mε = E−1/2
ε
(E1+εI)E−1/2
ε
. Using functional calculus on Mε with fc(λ) :=
λ
λ+c(1−λ) ∈(0, 1),
define the operator Sε := E−1/2
ε
fc(Mε)E1/2
ε
on H⊗n
A0 and choose the splitting
|z1⟩:= (Sε ⊗I⊗n
B0 )|U⟩,
|z2⟩:= ((I −Sε) ⊗I⊗n
B0 )|U⟩,
which trivially obeys |z1⟩+ |z2⟩= |U⟩. By spectral functional calculus and the elementary scalar
inequality 4cλ2µ ≤λ(λ + cµ)2 and 4(cµ)2λ ≤(cµ)(λ + cµ)2 for all λ, µ, c ≥0 (verified in Lean 4
thm12), we have
S†
εE1Sε ⪯S†
ε(E1 + εI)Sε = E1/2
ε
fc(Mε)2(I −Mε)E1/2
ε
⪯1
4c(E0 + εI),
(I −Sε)†E0(I −Sε) ⪯(I −Sε)†(E0 + εI)(I −Sε) = E1/2
ε
(1 −fc(Mε))2MεE1/2
ε
⪯c
4(E1 + εI).
Tensoring the first operator inequality with F1 ⪰0 and the second with F0 ⪰0 (which is possible
precisely because C†
n(Xi ⊗Yj) = Ei ⊗Fj is a single tensor!) gives
⟨z1|(E1 ⊗F1)|z1⟩≤1
4c
⟨U|E0 ⊗F1|U⟩+ ε⟨U|I ⊗F1|U⟩
 = p01 + ε Tr F1
4c
,
⟨z2|(E0 ⊗F0)|z2⟩≤c
4
⟨U|E1 ⊗F0|U⟩+ ε⟨U|I ⊗F0|U⟩
 = c(p10 + ε Tr F0)
4
.
Substituting into the triangle-inequality bound and taking ε →0+ yields
k ≤1
2
rp00p01
c
+ 1
2
√c p11p10
∀c > 0.
Taking the infimum over c > 0 (attained at c =
p
p00p01/(p11p10) when p11p10 > 0, or c →∞when
p11p10 = 0) gives k ≤(p00p01p10p11)1/4.
5


ARR-2026-2FJGZDVQCK8V4BD3 (v2)
Walled-Brauer B3,1(d) Choi-Splitting Classification
Theorem 2.3 (Universal Bell-fidelity ceiling and zero distillable entanglement). Under the hypotheses
of Lemma 2.2, for every n ≥1 and every n-copy separable (in particular LOCC) protocol Λ :
L((Cd⊗Cd)⊗n) →L(C2⊗C2) with nonzero output τ = Λ(ρ⊗n), the singlet fidelity F(τ) := ⟨Φ+|τ|Φ+⟩
Tr(τ)
(where |Φ+⟩=
1
√
2(|00⟩+ |11⟩)) satisfies
F(τ) ≤1 +
√
2
4
≈0.60355 < 1.
(7)
Consequently, ED(ρ) = 0; if ρΓ ̸⪰0, then ρ is unconditionally NPT bound entangled.
Proof. Set s := p00 + p11 ≥0, r := p01 + p10 ≥0, and N := Tr(τ) = s + r > 0. By AM–GM,
4p00p11 ≤s2 and 4p01p10 ≤r2 (Lean 4 thm12), so Lemma 2.2 implies 4k2 ≤4(p00p11p01p10)1/2 ≤sr.
Using the exact non-trigonometric algebraic identity (Lean 4 thm11)
2(s + 2k) −N
2 +
(s −r) −4k
2 = 2(s −r)2 + 32k2 ≤2(s −r)2 + 8sr = 2(s + r)2 = 2N2,
we obtain 2(s + 2k) −N ≤
√
2 N, i.e., F(τ) = p00+p11+2 Re⟨00|τ|11⟩
2N
≤s+2k
2N
≤1+
√
2
4
< 1. Because the
ceiling is independent of n, no sequence of LOCC protocols can achieve singlet fidelity converging
to 1, hence ED(ρ) = 0.
2.2
Complete Classification of U(d)-Covariant Product Maps
Every U(d)-covariant linear map E : L(Cd) →L(Cd) belongs to one of two symmetry classes:
• Transpose-covariant (E(UXU†) = UE(X)UT ): L(X) = aL Tr(X)I + bLXT , CP iff aL ≥0 and
|bL| ≤aL;
• Direct-covariant (E(UXU†) = UE(X)U†): M(X) = aM Tr(X)I + bMX, CP iff aM ≥0 and
aM + dbM ≥0.
Therefore a U(d)-covariant product map C = E1 ⊗E2 has four possible conjugacy pairings:
(a) Opposite conjugacy (XT , X): C(|u⟩⟨u|) = AI + BF is a Werner operator with
A = daLaM + aLbM + bLaM,
B = bLbM,
β = B
A.
(8)
(b) Opposite conjugacy (X, XT ): swapping Alice and Bob produces the exact same Werner operator
class (8) (with aL ↔aM, bL ↔bM).
(c) Same conjugacy (XT , XT ): C(|u⟩⟨u|) = AI + B|u⟩⟨u| is an isotropic operator with A =
da1a2 + a1b2 + b1a2, B = b1b2, where |b1| ≤a1 and |b2| ≤a2. For every d ≥3, we prove (Lean 4
thm09) that A + B = (d −1)a1a2 + (a1 + b1)(a2 + b2) ≥0 and A −B = (d −3)a1a2 + (a1 +
b1)a2 + a1(a2 + b2) + (a1a2 −b1b2) ≥0. Since (AI + B|u⟩⟨u|)Γ = AI + BF has eigenvalues
A ± B ≥0, every (XT , XT ) product map produces a PPT state for all d ≥3.
(d) Same conjugacy (X, X): C(|u⟩⟨u|) = AI+B|u⟩⟨u| is again an isotropic state. By the Horodecki–
Horodecki reduction criterion [5], an isotropic state on Cd ⊗Cd is either PPT (if B ≤A) or
strictly 1-copy distillable with ED > 0 (if B > A). Thus no (X, X) product map can ever yield
an NPT bound-entangled state (nor admit (2) by Theorem 2.3).
Hence every U(d)-covariant product map capable of producing NPT bound entanglement
for d ≥3 is without loss of generality of type (XT , X): L(X) = aL Tr(X)I + bLXT , M(X) =
aM Tr(X)I + bMX. Its Choi matrix is
J = p0 B0 + p1 B5 + p2 B14 + p3 B16,
p = (p0, p1, p2, p3) := (aLaM, aLbM, bLaM, bLbM), (9)
where B0 = IA0B0A1B1, B5 = IA0A1⊗|u⟩⟨u|B0B1, B14 = FA0A1⊗IB0B1, and B16 = FA0A1⊗|u⟩⟨u|B0B1.
6


ARR-2026-2FJGZDVQCK8V4BD3 (v2)
Walled-Brauer B3,1(d) Choi-Splitting Classification
Lemma 2.4 (Complete CP sign exclusions for (XT , X)). For every d ≥3 and every CP pair
L(X) = aL Tr(X)I + bLXT (aL ≥0, |bL| ≤aL) and M(X) = aM Tr(X)I + bMX (aM ≥0,
aM +dbM ≥0), the Werner state C(|u⟩⟨u|) = AI +BF is PPT (A+dB ≥0) in both of the following
complementary sign regimes:
(1) bL ≥0 (for any bM ≥−aM/d);
(2) bL < 0 and −aM/d ≤bM ≤0.
Consequently, strict NPT (A + dB < 0) forces aL > 0, bL < 0, and bM > 0. Setting α := −bL/aL
and γ := bM/aM (with the aM = 0 boundary ray treated as γ →+∞, i.e., p = (0, 1, 0, −α)), every
NPT (XT , X) map satisfies α ∈(1/d, 1] and
aM ≥0,
bM > 0,
bM(αd −1) > aM(d −α),
i.e.,
γ > d −α
dα −1 when aM > 0.
(10)
Proof. Multiplying A+dB by d > 0 gives two exact sum-of-nonnegative-terms identities (mechanized
in Lean 4 thm08):
(1) bL ≥0 :
d(A + dB) = aL
(d2 −1)aM + (aM + dbM)
 + dbL(aM + dbM) ≥0,
(2) bL < 0, bM ≤0 :
d(A + dB) = d
(d −2)aLaM + (aL + bL)aM

+ aL(daM + dbM) + d2(−bL)(−bM) ≥0,
using d ≥3, aL + bL ≥0, daM + dbM ≥aM + dbM ≥0, and (−bL)(−bM) ≥0. Thus A + dB < 0
requires bL < 0 and bM > 0 (hence aL ≥−bL > 0). Dividing A+dB = aL
aM(d−α)−bM(dα−1)
 <
0 by aL > 0 forces dα −1 > 0, i.e., α ∈(1/d, 1], and (10).
2.3
Walled-Brauer B3,1(d) Decomposition and Lossless 24 →17 Conjugation
Symmetrization
For any U ∈U(d), the product channel C = L ⊗M satisfies (U ⊗U) ◦C = C ◦(U ⊗U), so its Choi
operator J on HA0 ⊗HB0 ⊗HA1 ⊗HB1 commutes with V (U) := U ⊗U ⊗U ⊗U (contragredient
factor U on slot 1, i.e., HB0, and covariant factors U on slots {0, 2, 3}). By mixed Schur–Weyl
duality [11, 7, 1], this commutant is the image of the 24-dimensional walled-Brauer algebra B3,1(d),
spanned by the 24 basis diagrams {Bk}23
k=0 indexed by the lexicographic ordering of S4 via partial
transposition on slot 1 (Appendix A).
Because J and |u⟩⟨u| ⊗Iout are invariant under conjugation by V (U) = U ⊗U ⊗U ⊗U, Haar
twirling T (Q) :=
R
U(d) V (U) Q V (U)† dU preserves Hermiticity, PSDness, and (2a), (2b), (2d);
moreover, partial transposition on Hin = HA0 ⊗HB0 satisfies
T (Q)Γin =
Z
U(d)
(U ⊗U ⊗U ⊗U) QΓin (U ⊗U ⊗U ⊗U)† dU ⪰0
whenever QΓin ⪰0, so T also preserves (2c). Hence feasibility of (2) over all Hermitian Q ∈L((Cd)⊗4)
is equivalent to feasibility over the complex-Hermitian subspace H(B3,1(d)) := {Q ∈B3,1(d) : Q =
Q†}.
Lemma 2.5 (Exact 24-real-dimensional Hermitian space and lossless 24 →17 conjugation
symmetrization). Under the matrix adjoint B†
k = BkT on (Cd)⊗4, the involution k 7→kT on
{0, . . . , 23} has exactly 10 fixed points (Sself = {0, 1, 2, 5, 6, 7, 14, 16, 21, 23}) and 7 disjoint 2-cycles
(Spair = {(3, 4), (8, 12), (9, 18), (10, 13), (11, 19), (15, 20), (17, 22)}). Consequently:
(1) For d ≥4, the complex-Hermitian subspace H(B3,1(d)) has real dimension
dimR H(B3,1(d)) = 10 + 2 · 7 = 24 = 12 + 12 + 22 + 32 + 32,
spanned over R by {Bk}k∈Sself, the 7 real-symmetric pairs {Bk+BkT }(k,kT )∈Spair, and the 7 imagi-
nary skew-symmetric Hermitian operators {i(Bk−BkT )}(k,kT )∈Spair. At d = 3, dimR H(B3,1(d)) =
23.
7


ARR-2026-2FJGZDVQCK8V4BD3 (v2)
Walled-Brauer B3,1(d) Choi-Splitting Classification
(2) Define the 17-real-dimensional real-symmetric subspace S(B3,1(d)) := {Q = P23
k=0 xkBk : xk ∈
R, xkT = xk} (16-dimensional at d = 3). Because J, |u⟩, Iout, and all basis diagrams Bk have
purely real entries in the computational basis, entrywise complex-conjugation symmetrization
Q 7−→
eQ := 1
2
Q + Q

maps H(B3,1(d)) onto S(B3,1(d)) (annihilating all 7 imaginary skew-symmetric coordinates)
while preserving Hermiticity, PSDness, partial-transpose PSDness (since QΓin = (Q)Γin), and
every condition (2a)–(2d). Thus (2) is feasible in L((Cd)⊗4) if and only if it is feasible in the
17-real-dimensional real-symmetric subspace S(B3,1(d)).
Proof. Every Q = P
k ckBk ∈B3,1(d) satisfies Q† = P
k ckBkT , so Q = Q† ⇐⇒ckT = ck (in the
faithful regime d ≥4). Writing ck = xk + iyk gives yk = 0 on the 10 self-transpose diagrams, and
xkT = xk, ykT = −yk on each of the 7 transpose pairs, yielding 10+7+7 = 24 real parameters (verified
in Lean 4 thm14, thm16). For any Q ∈H(B3,1(d)) satisfying (2), entrywise complex conjugation
X 7→X is a positivity-preserving R-linear involution on Hermitian matrices fixing J, |u⟩⟨u|, Iout, and
every Bk (hence mapping i(Bk−BkT ) 7→−i(Bk−BkT )). Therefore Q also satisfies (2a)–(2d), and by
convexity of the PSD cone and linearity of (2d), eQ = 1
2(Q + Q) ∈S(B3,1(d)) satisfies (2a)–(2d).
Theorem 2.6 (Exact irrationality-free 5-irrep Wedderburn decomposition of B3,1(d)). For every
integer d ≥3, the walled-Brauer algebra B3,1(d) decomposes semisimply into five irreducible repre-
sentations Λ = {triv, sign, std, sym, anti} of dimensions (1, 1, 2, 3, 3), with exact Gram matrices in
the rational bases of Appendix A:
Gtriv = (1),
Gsign = (1),
Gstd =
 
2
−1
−1
2
!
,
Gsym(d) =



d
1
1
1
d
1
1
1
d


,
Ganti(d) =



d
1
−1
1
d
1
−1
1
d


.
(11)
For every d ≥3, all five Gram matrices are strictly positive definite (Lean 4 thm15: det Gstd = 3,
det Gsym(d) = (d −1)2(d + 2) > 0, det Ganti(d) = (d + 1)2(d −2) > 0). Let Φλ(Bk) := Gλ πλ(Bk)
denote the Gram-basis bilinear form matrix of Bk in irrep λ (all entries in Z[d], listed verbatim in
Appendix A). Then:
(1) Exact algebra homomorphism and adjoint symmetry: For every k, k1, k2 ∈{0, . . . , 23} and
every λ ∈Λ, Φλ(BkT ) = Φλ(Bk)T and Φλ(Bk1Bk2) = Φλ(Bk1)G−1
λ Φλ(Bk2) identically in Z[d]
(verified across all 576 diagram pairs in Lean 4 thm17–thm19).
(2) Exact PSD reduction for real-symmetric operators: For any X = X† = P23
k=0 xkBk ∈S(B3,1(d))
(xkT = xk ∈R), each Φλ(X) is real symmetric, and
X ⪰0 on (Cd)⊗4 ⇐⇒Φλ(X) ⪰0
∀λ ∈Λd,
where Λd = Λ for d ≥4 (faithful rank 24), while at d = 3 the non-contracted sign irrep has
multiplicity 0 in (C3)⊗4 by pigeonhole (Lean 4 thm20), so Λ3 = {triv, std, sym, anti} (physical
rank 23).
(3) Exact input partial transpose and condition (2d): Input partial transposition Γin on HA0 ⊗HB0
moves the contragredient factor from slot 1 to slot 0; conjugating by the unitary input swap
FA0B0 preserves PSDness and returns the operator to B3,1(d) as the exact diagram involution
FA0B0 BΓin
k
FA0B0 = BΓin(k) (Appendix A, Table 4). Hence QΓin ⪰0 ⇐⇒Φλ
 P
k xkBΓin(k)
 ⪰
0 for all λ ∈Λd. Moreover, the subspace |u⟩⊗Hout is spanned identically by the r = 0 basis
vectors of the two contracted irreps sym and anti, so (J −Q)(|u⟩⊗Iout) = 0 holds if and only if
row 0 and column 0 of Φsym(J −Q) and Φanti(J −Q) vanish identically (6 independent linear
equations on S(B3,1(d)), reducing PSDness of Φsym(J −Q) and Φanti(J −Q) to their trailing
2 × 2 principal subblocks).
8


ARR-2026-2FJGZDVQCK8V4BD3 (v2)
Walled-Brauer B3,1(d) Choi-Splitting Classification
Remark 2.7 (Direct-operator physical faithfulness check at d = 3 and d = 4). To eliminate any
risk of representation-theoretic sign or convention errors, our exact zero-float Python verifier (C15)
constructs the explicit 81 × 81 matrices of all 24 diagrams Bk at d = 3 and the explicit 256 × 256
matrices at d = 4 directly on (Cd)⊗4 and checks every active irrep Gram-basis matrix element
⟨er|Bk|ec⟩= (Φλ(Bk))r,c directly against the physical Hilbert-space inner products. At d = 3, the
physical commutant has exact rank 23 (the non-contracted sign irrep has multiplicity 0 by pigeonhole,
giving the 1-dimensional kernel P23
k=0 Φsign(Bk) Bk = 0), and all 24×(12 +22 +32 +32) = 552 active
matrix elements across all 4 physical irreps (triv, std, sym, anti) match the 81×81 operators identically.
At d = 4, the representation is faithful of exact rank 24, and all 24 × (12 + 12 + 22 + 32 + 32) = 576
matrix elements across all 5 irreps match the 256 × 256 operators identically.
3
Sharp Universal Dimensional Barrier dmin = 8 (d ∈{3, 4, 5, 6, 7})
By Lemma 2.5 and Theorem 2.6, for a fixed dimension d ≥3 and Choi vector p = (p0, p1, p2, p3),
feasibility of (2) is a 17-variable real SDP with block constraints J +Q ⪰0, QΓin ⪰0, (J −Q)red ⪰0,
and the 6 linear equations (J −Q)sym
0,j = (J −Q)anti
0,j = 0 (j = 0, 1, 2). A dual Farkas certificate is
a 51-component vector v ∈Z51 encoding symmetric positive semidefinite blocks Y +
λ ⪰0, Y Γ
λ ⪰0,
Y −
λ ⪰0 (λ ∈Λd, with Y +
sign = Y Γ
sign = Y −
sign = 0 at d = 3, and 2 × 2 trailing blocks for Y −
sym, Y −
anti)
plus 6 free Lagrange multipliers νsym, νanti ∈Z3 satisfying the 17 exact Q-stationarity equations:
X
k∈Pr

⟨Y +, Φ(Bk)⟩+⟨Y Γ, Φ(BΓin(k))⟩−⟨Y −, Φred(Bk)⟩−⟨ν, Φrow0(Bk)⟩

= 0
(r = 1, . . . , 17), (12)
where P1, . . . , P17 are the 17 transpose orbits of {0, . . . , 23}. If (12) holds, then any primal feasible
Q ∈S(B3,1(d)) must satisfy
0 ≤⟨Y +, J + Q⟩+ ⟨Y Γ, QΓin⟩+ ⟨Y −, (J −Q)red⟩+ ⟨ν, (J −Q)row0⟩=
3
X
j=0
Wj pj,
(13)
where Wj := ⟨Y +, Φ(Bkj)⟩+ ⟨Y −, Φred(Bkj)⟩+ ⟨ν, Φrow0(Bkj)⟩for (k0, k1, k2, k3) = (0, 5, 14, 16).
Consequently, P3
j=0 Wjpj < 0 is a strict, unconditional infeasibility certificate.
Lemma 3.1 (Bernstein continuum refutation and strict affine ∆-slope criterion). Fix d ≥3 and a
closed subinterval [a, b] ⊆[1/d, 1]. Let v ∈Z51 satisfy PSDness on all active blocks Λd and exact
stationarity (12), with induced functional (W0, W1, W2, W3) ∈Z4. Define the quadratic polynomial
Qdual(α) := (W3 −dW2)α2 + (dW0 + W2 −W1 −dW3)α + (dW1 −W0)
(14)
and the affine ∆-slope g(α) := W1 −αW3. If the three Bernstein coefficients of Qdual on [a, b] and
the two affine slope endpoints satisfy the strict inequalities
Qdual(a) < 0,
2(W3 −dW2)ab+(dW0 +W2 −W1 −dW3)(a+b)+2(dW1 −W0) < 0,
Qdual(b) < 0,
(15)
and
g(a) < 0,
g(b) < 0,
(16)
then no NPT (XT , X) product map with ratio α = −bL/aL ∈[a, b] (including both aM > 0 and the
boundary ray aM = 0) admits a Choi-splitting witness Q satisfying (2).
Proof. Write any α ∈[a, b] as α = (1 −t)a + tb with t ∈[0, 1]. By the Bernstein identity (Lean 4
thm21),
Qdual(α) = (1 −t)2Qdual(a) + t(1 −t)
2Aab + B(a + b) + 2C
 + t2Qdual(b) < 0,
and by convexity of affine functions (Lean 4 thm22), g(α) = (1 −t)g(a) + tg(b) < 0 strictly for every
α ∈[a, b]. Now let (L, M) be any NPT (XT , X) product map with −bL/aL = α ∈[a, b].
9


ARR-2026-2FJGZDVQCK8V4BD3 (v2)
Walled-Brauer B3,1(d) Choi-Splitting Classification
• Boundary ray aM = 0: Here bM > 0 and p = aLbM(0, 1, 0, −α), so P
j Wjpj = aLbM(W1 −
αW3) = aLbMg(α) < 0, contradicting (13).
• Interior aM > 0: By Lemma 2.4, γ = bM/aM >
d−α
dα−1 (and α > 1/d), so write γ =
d−α
dα−1 + ∆
with ∆> 0. Dividing p = aLaM(1, γ, −α, −αγ) by aLaM > 0 yields
1
aLaM
3
X
j=0
Wjpj = W0 −αW2 +
 d −α
dα −1 + ∆

(W1 −αW3) = Qdual(α)
dα −1 + ∆g(α) < 0,
contradicting (13).
Theorem 3.2 (Sharp universal dimensional barrier dmin = 8). For every integer d ∈{3, 4, 5, 6, 7}
and every U(d)-covariant product CP map C = L ⊗M producing an NPT state ρ ∝C(|u⟩⟨u|),
the Choi-splitting SDP (2) is strictly infeasible. Consequently, dmin = 8 is the sharp minimal local
dimension for U(d)-covariant product-map Choi-splitting NPT bound entanglement.
Proof. By Section 2.2 and Lemma 2.4, any NPT U(d)-covariant product map reduces to (XT , X)
with α = −bL/aL ∈(1/d, 1]. For each d ∈{3, 4, 5, 6, 7}, Appendix B (Tables 6 and 7) gives an explicit
gapless partition of [1/d, 1] by Nd ∈{1, 1, 1, 2, 4} subintervals (1 interval [1/d, 1] for d = 3, 4, 5; 2
intervals [1/6, 1/2] ∪[1/2, 1] for d = 6; 4 intervals [1/7, 1/2] ∪[1/2, 3/5] ∪[3/5, 18/25] ∪[18/25, 1]
for d = 7) together with an exact integer vector v ∈Z51 on every subinterval. All 9 certificates
satisfy strict Sylvester positive definiteness on every active dual block (12 blocks at d = 3 with
v1 = v18 = v35 = 0; 15 blocks at d = 4, 5, 6, 7), all 17 exact stationarity equations (12), strict
Bernstein negativity (15), and strict affine slope negativity (16). Every single one of the 9 certificates
across all five dimensions d ∈{3, 4, 5, 6, 7} is formally verified in standalone Lean 4.36.0 (thm23–
thm28) and exact-Z Python (C09–C13). Figure 1 displays the 4-subinterval continuum refutation at
the critical boundary dimension d = 7.
0.2
0.3
0.4
0.5
0.6
0.7
0.8
0.9
1.0
CP ratio ® = ¡bL=aL 2 [1=7; 1]
−1.0
−0.8
−0.6
−0.4
−0.2
0.0
Normalized Q (i)
dual(®)=Si
Feasibility threshold ( = 0)
(a) Strictly negative dual quadratic Q (i)
dual(®) < 0
I1 = [1
7; 1
2]
I2 = [1
2; 3
5]
I3 = [3
5; 18
25]
I4 = [18
25; 1]
0.2
0.3
0.4
0.5
0.6
0.7
0.8
0.9
1.0
CP ratio ® = ¡bL=aL 2 [1=7; 1]
−1.0
−0.8
−0.6
−0.4
−0.2
0.0
Normalized affine slope gi(®)= ~Si
Strict sign threshold ( < 0)
(b) Strictly negative ¢-slope gi(®) = W (i)
1
¡ ®W (i)
3
< 0
I1 = [1
7; 1
2]
I2 = [1
2; 3
5]
I3 = [3
5; 18
25]
I4 = [18
25; 1]
Figure 1: Exact 4-subinterval continuum dual Farkas refutation at the critical barrier dimension
d = 7 (C13a–C13d, Lean 4 thm27): (a) normalized quadratic dual form Q(i)
dual(α)/Si < 0 with
strictly negative Bernstein upper envelopes (dashed); (b) strictly negative affine ∆-slope gi(α)/ ˜Si =
(W (i)
1
−αW (i)
3 )/ ˜Si < 0 across [1/7, 1], simultaneously refuting all ∆> 0 and the aM = 0 boundary
ray.
4
Universal All-d ≥8 Constant-Map Quadratic Witness
Having proved that d ≤7 is universally impossible, we first show that a single dimension-independent
CP product map suffices for every integer d ≥8 simultaneously via an explicit quadratic polynomial
splitting matrix in d.
10


ARR-2026-2FJGZDVQCK8V4BD3 (v2)
Walled-Brauer B3,1(d) Choi-Splitting Classification
Theorem 4.1 (Universal all-d ≥8 constant-map NPT bound-entanglement family). Let L(X) =
5 Tr(X)I −3XT and M(X) = Tr(X)I + 2X (Choi vector p = (5, 10, −3, −6), both strictly CP for
all d ≥2). Define the real-symmetric splitting matrix
Quniv(d) :=
1
20 d2
23
X
k=0
mk(d) Bk ∈S(B3,1(d)),
(17)
where all 24 exact quadratic polynomials mk(d) ∈Z[d] are tabulated verbatim in Appendix C (Table 9).
Then for every integer d ≥8:
(1) The output Werner state ρuniv(d) ∝(5d + 7)I −6F has βd = −
6
5d+7, hence normalized NPT
depth (−βd) · d =
6d
5d+7 ∈
48
47, 6
5
 (strictly NPT and 1-copy undistillable for every d ≥8; Lean 4
thm29).
(2) All 10 matrix entries in row 0 and column 0 of Φsym(J −Quniv(d)) and Φanti(J −Quniv(d))
vanish identically as polynomials in Z[d] (Lean 4 thm30).
(3) Writing d = 8 + u (u ≥0), all 28 leading principal Sylvester minors across all 15 active PSD
blocks of J + Quniv(d), Quniv(d)Γin, and (J −Quniv(d))red lie strictly in Z>0[u] (every coefficient
strictly positive; Lean 4 thm31–thm33).
By Theorem 2.3, ρuniv(d) is unconditionally NPT bound entangled for every integer d ≥8.
Proof. For d = 8 + u (u ≥0), every entry of 20d2Φλ(J ± Quniv(d)) and 20d2Φλ(Quniv(d)Γin) is an
exact polynomial in Z[u]. Direct symbolic evaluation confirms that all 10 row-0/column-0 entries of
Φsym(J −Quniv) and Φanti(J −Quniv) are the zero polynomial, and all 28 leading principal minors
(1 + 1 + 2 + 3 + 3 = 10 for J + Q, 10 for QΓin, and 1 + 1 + 2 + 2 + 2 = 8 for (J −Q)red) have strictly
positive integer coefficients in u = d −8, hence are strictly positive for every u ≥0 (Lean 4 thm02,
thm30–thm33; Python C04).
Remark 4.2 (O(1) saturation of constant maps). Although Theorem 4.1 settles all-d ≥8 existence
with a single constant pair (L, M), its normalized NPT depth saturates at limd→∞(−βd) · d = 6
5 =
O(1). Achieving unbounded asymptotic NPT depth requires allowing the channel ratio γd = bM/aM
to grow with d.
5
Proved All-d ≥8 Θ(
√
d) NPT Depth Scaling and Certified Ladder
Define the optimal U(d)-covariant product-map Choi-splitting NPT depth at local dimension d ≥8:
µ∗(d) := sup
(−β) · d : ∃CP (L, M) of type (XT , X) and Q ∈H(B3,1(d)) satisfying (2)
	. (18)
We now prove unconditionally that µ∗(d) = Θ(
√
d) for every integer d ≥8, via two explicit all-d
symbolic certificates—an Ω(
√
d) primal witness family and an O(
√
d) dual upper bound—both
formally mechanized in Lean 4.36.0.
Theorem 5.1 (Unconditional all-d ≥8 Θ(
√
d) NPT depth scaling). Let s :=
√
d. For every integer
d ≥8:
(1) Explicit all-d ≥8 Ω(
√
d) primal lower bound (C17, Lean 4 thm34–thm37): Consider the
d-dependent CP product maps
L(X) = 3 Tr(X)I −2XT ,
Md(X) = 5 Tr(X)I + 3
√
d X,
(19)
with Choi vector p(s) = (15, 9s, −10, −6s) and real-symmetric splitting matrix
Q√
d(s) :=
1
20 s6
23
X
k=0
m
√
d
k (s) Bk ∈S(B3,1(d)),
(20)
11


ARR-2026-2FJGZDVQCK8V4BD3 (v2)
Walled-Brauer B3,1(d) Choi-Splitting Classification
where all 24 exact integer polynomials m
√
d
k (s) ∈Z[s] (maximum degree 6, integer coefficients
in [−397, 517]) are tabulated verbatim in Appendix D (Table 10). Then Q√
d(
√
d) strictly
satisfies (2a)–(2d) for every integer d ≥8, producing an unconditionally NPT bound-entangled
Werner state with normalized NPT depth
µ∗(d) ≥(−βd) · d =
6d
√
d
15d + 9
√
d −10
= 2
5
√
d −6
25 +
154
√
d −60
25(15d + 9
√
d −10)
> 2
5
√
d −6
25.
(21)
In particular, (−βd) · d > 1 already at d = 8 (
96
√
2
110+18
√
2 ≈1.00229 > 1), and ρd is 1-copy
undistillable (βd > −1/2) for every d ≥8.
(2) Explicit all-d ≥8 O(
√
d) dual upper bound (C18, Lean 4 thm38–thm41): Every U(d)-
covariant product CP map (L, M) admitting a Choi-splitting witness Q ∈H(B3,1(d)) satisfy-
ing (2) obeys all three unconditional upper bounds simultaneously for every integer d ≥8:
(−βd) · d <
√
d,
(−βd) · d < 11
20
√
d + 3
2,
(−βd) · d <
51
100
√
d + 2.
(22)
Proof. Observe first that for every integer d ≥8, 25d ≥200 > 196 = 142 and 1600d ≥12800 >
12769 = 1132 (Lean 4 thm05), so the shifted real variable
t := 5
√
d −14 > 0
(and r := 40
√
d −113 > 0)
is strictly positive for every integer d ≥8. Consequently, any polynomial P(s) ∈Z[s] whose exact
shifted polynomial 5deg P P
 14+t
5
 ∈Z[t] has all strictly positive coefficients (checked by shift5_14
and pAllPos) satisfies P(
√
d) > 0 for every integer d ≥8 (and similarly for 40s = 113 + r).
Proof of (1) (Ω(
√
d) lower bound): For the maps (19), A(s) = 15s2 + 9s −10 and B(s) = −6s,
giving A(s) ± B(s) = 15s2 + (9 ∓6)s −10 > 0 for all s > 14/5, A(s) + 2B(s) = 15s2 −3s −10 > 0
(hence 1-copy undistillable), and strict NPT 6s3 −(15s2 + 9s −10) > 0 for all s > 113/40 (since
403(6s3 −15s2 −9s + 10) has all strictly positive coefficients in r = 40s −113 > 0; Lean 4 thm34).
The algebraic identity 25(6s3) −(10s −6)(15s2 + 9s −10) = 154s −60 > 0 directly proves (21). For
20s6Q√
d(s) = P23
k=0 m
√
d
k (s)Bk:
• All 10 entries in row 0 and column 0 of Φsym(20s6(J −Q√
d)) and Φanti(20s6(J −Q√
d)) vanish
identically in Z[s] (Lean 4 thm35).
• Every one of the 28 leading principal Sylvester minors across all 15 active blocks of 20s6(J +Q√
d),
20s6QΓin
√
d, and 20s6(J−Q√
d)red maps under shift5_14 into Z>0[t] (Lean 4 thm36–thm37; Python
C17).
By Theorem 2.6 and Theorem 2.3, ρd is unconditionally NPT bound entangled for every integer
d ≥8.
Proof of (2) (O(
√
d) upper bound): Construct the closed-form 51-component symbolic dual certifi-
cate Yub(s) ∈Z[s]51 (scaled by common positive denominator Dpoly(s) = 900 s8(s2 −1)2(s2 +1)(s2 +
2)2 > 0) defined explicitly in Appendix D, with 7 active blocks (Y Γ
triv, Y Γ
sign, Y Γ
std, Y Γ
sym, Y Γ
anti, Y −
triv, Y −
std)
and all other dual blocks identically zero. Exact polynomial verification in Z[s] establishes (Lean 4
thm38–thm39; Python C18):
• All 17 real-symmetric Q-stationarity equations (12) vanish identically in Z[s].
• Factoring out the positive scalar prefactors of each of the 7 active blocks leaves compact integer
polynomial blocks (cb_v17–cb_v38) whose 13 leading principal Sylvester minors all lie strictly
in Z>0[t] (t = 5
√
d −14 > 0). Hence all 7 active blocks are strictly positive definite for every
integer d ≥8.
12


ARR-2026-2FJGZDVQCK8V4BD3 (v2)
Walled-Brauer B3,1(d) Choi-Splitting Classification
• Clearing the positive common factor 9(s2 + 1), the induced functional W(s) with compo-
nents W0(s), W1(s), W2(s), and W3(s) (printed verbatim in Appendix D) satisfies W0(s) > 0,
−W1(s) > 0, W2(s) > 0, and W3(s) > 0 strictly in Z>0[t].
Now let (L, M) be any feasible (XT , X) product map at integer dimension d ≥8 with α =
−bL/aL ∈(1/d, 1]. By (13), P3
j=0 Wj(s)pj ≥0. First, aM = 0 is immediately excluded because
then P
j Wjpj = aLbM(W1(s) −αW3(s)) < 0 (since W1(s) < 0 and −W3(s) < 0). Hence aM > 0;
setting γ = bM/aM > 0, the dual inequality reads
W0(s) −αW2(s) + γ
W1(s) −αW3(s)
 ≥0
=⇒
γ ≤W0(s) −αW2(s)
αW3(s) −W1(s),
since αW3(s) −W1(s) > 0. The normalized NPT depth is (−βd) · d =
dαγ
d−α+γ . Because x 7→
dαx
d−α+x
is strictly increasing for x > 0 (as d −α > 0), for any positive target ceiling K(s) > 0 the strict
inequality (−βd) · d < K(s) holds for every feasible (α, γ) whenever
K(s)
d −α + γ
 −dαγ > 0
at γ = W0(s) −αW2(s)
αW3(s) −W1(s),
provided dα ≥K(s) (note that if dα < K(s), then (−βd) · d = dα
γ
d−α+γ < dα < K(s) holds
automatically!). Multiplying by the strictly positive denominator αW3(s) −W1(s) > 0 yields the
quadratic in α:
AQ(s) α2 + BQ(s) α + CQ(s) > 0,
where (with d = s2)
AQ(s) := s2W2(s) −K(s)W3(s),
BQ(s) := K(s)
s2W3(s) + W1(s) −W2(s)
 −s2W0(s),
CQ(s) := K(s)
W0(s) −s2W1(s)
.
For each of the three target ceilings K(s) ∈
s, 11
20s + 3
2,
51
100s + 2
	, exact polynomial verification
(Lean 4 thm40–thm41; Python C18) proves that both AQ(s) and the discriminant 4AQ(s)CQ(s) −
BQ(s)2 (with denominators cleared) map under shift5_14 strictly into Z>0[t].
By quadratic
positivity (4A(Ax2 +Bx+C) = (2Ax+B)2 +(4AC −B2) > 0, Lean 4 thm40), AQ(s)α2 +BQ(s)α+
CQ(s) > 0 for all α ∈R, hence (−βd) · d < K(
√
d) for every feasible product map and every integer
d ≥8.
Corollary 5.2 (Sharp asymptotic scaling constant window). The optimal U(d)-covariant product-
map Choi-splitting NPT depth satisfies µ∗(d) = Θ(
√
d) with the unconditional asymptotic constant
bounds
2
5 ≤lim inf
d→∞
µ∗(d)
√
d
≤lim sup
d→∞
µ∗(d)
√
d
≤
51
100.
(23)
Remark 5.3 (Numerical optimum inside the proved corridor). High-precision numerical interior-
point SDP solves of the 17-variable B3,1(d) problem at d ∈{64, 256, 1024, 4096, 16384} indicate that
µ∗(d)/
√
d approaches ≈0.4376, sitting squarely inside our rigorously proved corridor [0.4000, 0.5100].
Proposition 5.4 (Machine-checked Faisal d = 8, +33.99% deepening, and certified rational dyadic
ladder). Complementing the all-d symbolic theorems, Table 2 records 7 exact rational fixed-dimension
primal witnesses (explicit 24-vectors in Appendix C, Table 8), all formally verified across all 5 irreps
of B3,1(d) in Lean 4.36.0 (thm42–thm44) and zero-float Python (C01, C02, C05–C08):
(1) Faisal’s d = 8 witness (C01, thm42): β = −3/23, (−β) · 8 = 24/23 ≈1.04348 (first standalone
Lean 4 verification).
(2) Sharpened d = 8 deepening (C02, thm43): (−β) · 8 = 1980/1871 ≈1.05826, improving the
NPT excess (−β) · 8 −1 over Faisal’s 1/23 to 109/1871—an exact ratio of 2507/1871 > 1.3399
(+33.99% deeper into the NPT region).
13


ARR-2026-2FJGZDVQCK8V4BD3 (v2)
Walled-Brauer B3,1(d) Choi-Splitting Classification
(3) Certified rational dyadic ladder d ∈{16, 32, 64, 128, 256} (C05–C08, thm44): Strictly increasing
rational depth reaching (−β) · 256 = 179712/26615 ≈6.75228, with (−β) · 256/
√
256 =
11232/26615 ≈0.42202 > 0.42.
Table 2: Certified exact rational witnesses across d ∈{8, 16, 32, 64, 128, 256} (Appendix C, Table 8;
Lean 4 thm42–thm44), lying cleanly inside the proved all-d ≥8 corridor [ 2
5
√
d−6
25, min(
√
d, 51
100
√
d+
2)].
Witness
d
(aL, bL; aM, bM)
Exact (−βd) · d
Numeric
(−βd)·d
√
d
Proved LB / UB
Faisal [4] (C01)
8
(15, −9; 6, 37/3)
24/23
1.0435
0.3689
1.0023 / 2.8284
Sharp d = 8 (C02)
8
(400, −250; 1, 99/50)
1980/1871
1.0583
0.3742
1.0023 / 2.8284
Ladder (C05)
16
(32, −20; 1, 11/4)
44/29
1.5172
0.3793
1.4436 / 4.0000
Ladder (C06)
32
(200, −130; 1, 19/5)
416/185
2.2486
0.3975
2.0850 / 4.8850
Ladder (C07)
64
(200, −130; 1, 27/5)
22464/6875
3.2675
0.4084
3.0059 / 6.0800
Ladder (C08a)
128
(200, −130; 1, 38/5)
63232/13495
4.6856
0.4142
4.3189 / 7.7700
Ladder (C08b)
256
(200, −130; 1, 54/5)
179712/26615
6.7523
0.4220
6.1842 / 10.1600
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
Local dimension d
0.90
0.95
1.00
1.05
1.10
1.15
1.20
1.25
Normalized NPT depth (¡¯d) ¢ d
Sep. mixture
101=100
NO rank-1
NPT witness
(9 Farkas certs)
dmin = 8
(a) Sharp barrier dmin = 8 and d = 4 separable-mixture gap
Refuted rank-1 product cone (d 2
©
3: : 7
ª
)
Lean-certified Farkas barrier (d = 3; 4; 5; 6; 7)
d = 4 rank-2 separable mixture (101=100)
Universal quadratic 
6d
5d + 7 (Thm. 4.1)
All-d ­(
p
d) family (Thm. 5.1)
Faisal d = 8 (24=23 ¼ 1:0435)
Sharpened d = 8 (1980=1871, +33:99%)
8
16
32
64
128
256
512
Local dimension d (log2  scale)
1
2
4
8
16
Normalized NPT depth (¡¯d) ¢ d (log2  scale)
(b) Proved all-d ¸ 8 £(
p
d) depth-scaling corridor
Proved £(
p
d) corridor (all d ¸ 8)
Proved dual UB min(
p
d;
51
100
p
d + 2)
Proved primal LB 
6d
p
d
15d + 9
p
d ¡ 10 > 2
5
p
d ¡ 6
25
Universal quadratic 
6d
5d + 7 ! 6
5 (O(1))
Certified rational ladder (d = 8 … 256)
Figure 2: (a) Sharp dimensional phase transition at dmin = 8 contrasting the 5 Lean-certified refuted
dimensions d ∈{3, 4, 5, 6, 7}, the d = 4 rank-2 separable-mixture solution at 101/100, Faisal’s
d = 8 state (24/23), and the sharpened d = 8 witness (1980/1871, +33.99% excess). (b) Proved
unconditional all-d ≥8 Θ(
√
d) depth-scaling corridor between Theorem 5.1(1)’s explicit primal lower
bound
6d
√
d
15d+9
√
d−10 and Theorem 5.1(2)’s explicit dual upper bound min(
√
d, 51
100
√
d + 2), together
with the 6-rung rational dyadic ladder (d = 8 . . . 256) and the O(1)-saturating universal quadratic
curve
6d
5d+7.
6
The d = 4 Rank-2 Separable-Mixture Gap
Theorem 3.2 proves that no U(d)-covariant rank-1 product map C = L ⊗M solves the Choi-splitting
SDP (2) for any d ≤7. A natural question is whether this barrier persists for general U(d)-covariant
separable CP maps C = P
r Lr ⊗Mr (which still prepare Werner states and still satisfy Theorem 2.1!).
We show that the answer is sharply no: the SDP (2) already admits an exact NPT solution at d = 4
with Schmidt rank 2.
Theorem 6.1 (Exact d = 4 rank-2 separable-mixture SDP feasibility and non-factorizability). At
local dimension d = 4, let P map
±
(X) := Tr(X)I ± XT (both extremal CP maps on L(C4)) and define
the two strictly CP direct-covariant maps
M1(X) := 2121 Tr(X)I + 8X,
M2(X) := 1443 Tr(X)I + 5058X.
14


ARR-2026-2FJGZDVQCK8V4BD3 (v2)
Walled-Brauer B3,1(d) Choi-Splitting Classification
Consider the rank-2 separable U(4)-covariant CP map
C := 1
2

P map
+
⊗M1 + P map
−
⊗M2

,
(24)
whose Choi vector is p = (p0, p1, p2, p3) = (1782, 2533, 339, −2525) (Lean 4 thm10). Then:
(1) C(|u⟩⟨u|) = 10000 I −2525 F is a strictly NPT, 1-copy undistillable Werner operator at d = 4
with (−β) · 4 = 101
100 > 1 (β = −101
400 > −1
2).
(2) The explicit real-symmetric matrix Qsep = 1
20
P23
k=0 msep
k Bk ∈S(B3,1(4)) (Appendix C, Table 8)
strictly satisfies all four Choi-splitting conditions (2a)–(2d) across all 5 irreps of B3,1(4) (Lean 4
thm45; Python C14).
(3) The Choi vector p has non-zero rank-1 determinantal obstruction
p0p3 −p1p2 = 1782(−2525) −2533(339) = −5,358,237 ̸= 0,
(25)
proving that C cannot be written as a single-tensor product L ⊗M (Lean 4 thm46).
Remark 6.2 (Pinpointing the exact structural obstruction between d = 4 and dmin = 8). Theo-
rem 6.1 does not prove NPT bound entanglement at d = 4: while C satisfies every assumption of
Theorem 2.1 (giving tensor-power closure and reverse-block positivity (4) for all n ≥1), its adjoint
C†(Xi ⊗Yj) = 1
2
(P map
+
)†(Xi) ⊗M†
1(Yj) + (P map
−
)†(Xi) ⊗M†
2(Yj)
 is a rank-2 sum rather than a
single tensor Ei ⊗Fj. Consequently, the single-tensor gauge splitting step (6) in Lemma 2.2 (Faisal’s
Lemma 5) cannot be applied without coupling Alice’s operator choice Sε to Bob’s branch index.
Whether an operator-valued extension of Lemma 2.2 exists for rank-2 separable maps remains
a concrete, tightly localized open problem (note that at d = 4, β = −101/400 lies well inside
the conjectured NPT bound-entangled range β ∈[−1/2, −1/4) [2, 3]). Figure 3 illustrates the
strict positivity of the contracted 3 × 3 minors of Q√
d(s) alongside the d = 4 separable-mixture
decomposition.
10
20
30
40
50
60
Local dimension d ¸ 8
104
105
106
107
108
109
1010
1011
Exact contracted 3 £ 3 Sylvester determinant
(a) Strict positivity of Qp
d(s) contracted 3 £ 3 minors
det ©sym(J + Qp
d)
det ©anti(J + Qp
d)
det ©sym(Q ¡in
p
d)
det ©anti(Q ¡in
p
d)
p0
p1
p2
p3
m1; 0
m1; 1
m2; 0
m2; 1
−2000
0
2000
4000
6000
Exact integer weight (denominator 1)
1782
2533
339
-2525
2121
8
1443
5058
Choi vector p
det(p) = ¡5;358;237 ≠0
CP branches M1; M2
(mi; 0; mi; 1 > 0)
(b) d = 4 rank-2 separable mixture C = 1
2(P map
+
­ M1 + P map
¡
­ M2)
Figure 3: (a) Exact unscaled contracted 3 × 3 Sylvester determinants of Φsym and Φanti for J + Q√
d
and QΓin
√
d across d ≥8, all certified strictly positive in Z>0[5
√
d −14] (Lean 4 thm37). (b) Exact
integer decomposition of the d = 4 rank-2 separable-mixture Choi vector p = (1782, 2533, 339, −2525)
into two strictly CP branches C = 1
2(P map
+
⊗M1 + P map
−
⊗M2) with non-factorizability determinant
−5,358,237 ̸= 0.
7
Formal Verification Architecture and Trust Boundary
Every algebraic, polynomial, representation-theoretic, dual-Farkas, and Sylvester-minor claim in
this paper is independently verified by two orthogonal artifact stacks shipped inside the submission
bundle:
15


ARR-2026-2FJGZDVQCK8V4BD3 (v2)
Walled-Brauer B3,1(d) Choi-Splitting Classification
1. Standalone zero-import Lean 4.36.0: The file lean/WalledBrauerNPTBoundEntanglement.
lean (2,081 lines, 46 named theorems thm01–thm46) compiles under lean -DwarningAsError=true
with zero errors and zero warnings. Verbatim #print axioms output across all 46 theorems
(data/lean_axioms_audit.txt) confirms 0 sorryAx, 0 Lean.ofReduceBool (no native_decide),
and 0 custom axioms—relying solely on Lean 4’s standard core axioms (propext, Classical.choice,
Quot.sound, with 7 theorems axiom-free).
2. AST-audited zero-float Python suite: The self-contained exact Z/Q verifier src/verify_
walled_brauer_exact.py and test suite tests/test_walled_brauer_exact.py audit all 18 cer-
tificates (C01–C18) with an automated AST gate certifying AST_AUDIT = (0, 0, 0) (zero
float literals/calls, zero math/numpy/scipy/random imports), passing 27/27 pytest tests un-
der pytest -W error.
Transparent Lean-vs-Prose Trust Boundary.
To maintain strict audit transparency, Table 3
delineates which links of the proof chain are formally mechanized in zero-import Lean 4.36.0 versus
proved analytically in prose in Section 2.
Table 3: Exact verification scope and Lean-vs-prose trust boundary across the entire proof chain.
Proof Component
Mechanized in Zero-Import Lean 4.36.0
Proved Analytically in Prose
Polynomial ring Z[x], shift d =
8 + u, 5
√
d = 14 + t, 40
√
d =
113 + r
thm01–thm05 (100% kernel-checked)
Elementary real inequality
√
d >
14/5, 113/40 (∀d ≥8)
Werner positivity, NPT/1-copy
criteria, both CP sign exclusions,
(XT , XT ) PPT
thm06–thm10 (100% kernel-checked)
(X, X) isotropic distillability via
Horodecki–Horodecki [5]
LOCC-to-SDP bridge:
parity
count, gauge inequality, AM–GM,
Bell ceiling
thm11–thm13 (exact scalar core)
Matrix-valued spectral functional
calculus & reverse-block PSD
(Thm. 2.1, Lem. 2.2)
B3,1(d) 24-vs-17 dims, Gram PD,
involutions, 576-pair hom., d = 3
pigeonhole
thm14–thm20 (100% kernel-checked)
Haar twirling T
onto B3,1(d);
Sylvester criterion over R; direct
81 × 81 & 256 × 256 matrices in
Python (C15)
Sharp barrier d ∈{3, 4, 5, 6, 7}
(all 9 Farkas 51-vectors, Bern-
stein + strict slope)
thm21–thm28 (ALL 5 dimensions d =
3, 4, 5, 6, 7 kernel-checked!)
Standard SDP weak duality (13)
Universal all-d ≥8 quadratic wit-
ness (10 zeros + 28 Sylvester mi-
nors)
thm29–thm33 (100% kernel-checked)
Sylvester PD equivalence for real
symmetric matrices
All-d ≥8 Θ(
√
d) primal LB (28
minors) & dual UB (13 minors, 3
bounds)
thm34–thm41 (100% kernel-checked)
Monotonicity of x
7→
dαx
d−α+x
(Sec. 5)
Faisal d = 8, sharp d = 8, ladder
d = 16..256, d = 4 sep. gap
thm42–thm46 (100% kernel-checked)
Rank-2 obstruction to Lemma 2.2
(Sec. 6)
8
Conclusion
We have established a complete, self-contained classification of U(d)-covariant Choi-splitting NPT
bound entanglement inside the walled-Brauer algebra B3,1(d): (i) a first-principles proof of the
undistillability bridge (2) ⇒Fn ≤1+
√
2
4
< 1 ⇒ED = 0 and the lossless 24-Hermitian →17-real-
symmetric reduction; (ii) the sharp universal barrier dmin = 8 mechanized across all five dimensions
d ∈{3, 4, 5, 6, 7}; (iii) a universal constant-map all-d ≥8 quadratic witness; (iv) unconditional
all-d ≥8 Θ(
√
d) NPT depth scaling pinning µ∗(d)/
√
d ∈[ 2
5, 51
100] asymptotically; and (v) the exact
d = 4 rank-2 separable-mixture gap isolating single-tensor adjoint factorization as the sole remaining
barrier between d = 4 and dmin = 8.
16


ARR-2026-2FJGZDVQCK8V4BD3 (v2)
Walled-Brauer B3,1(d) Choi-Splitting Classification
References
[1] Georgia Benkart, Manish Chakrabarti, Thomas Halverson, Robert Leduc, Chanyoung Lee, and
Jeffrey Stroomer. Tensor product representations of general linear groups and their connections
with Brauer algebras. Journal of Algebra, 166(3):529–567, 1994.
[2] David P. DiVincenzo, Peter W. Shor, John A. Smolin, Barbara M. Terhal, and Ashish V.
Thapliyal. Evidence for bound entangled states with negative partial transpose. Physical
Review A, 61(6):062312, 2000.
[3] W. Dür, J. I. Cirac, M. Lewenstein, and D. Bruß. Distillability and partial transposition in
bipartite systems. Physical Review A, 61(6):062313, 2000.
[4] Islam Faisal. Bound entanglement with negative partial transpose exists. arXiv preprint
arXiv:2611.34921v1, November 2026.
[5] Michał Horodecki and Paweł Horodecki. Reduction criterion of separability and limits for a
class of distillation protocols. Physical Review A, 59(6):4206–4216, 1999.
[6] Michał Horodecki, Paweł Horodecki, and Ryszard Horodecki. Mixed-state entanglement and
distillation: Is there a “bound” entanglement in nature? Physical Review Letters, 80(24):5239–
5242, 1998.
[7] Kazuhiko Koike. On the decomposition of tensor products of the representations of the classical
groups: By means of the universal characters. Advances in Mathematics, 74(1):57–86, 1989.
[8] Łukasz Pankowski, Marco Piani, Michał Horodecki, and Paweł Horodecki. A few steps more
towards NPT bound entanglement. IEEE Transactions on Information Theory, 56(8):4085–4100,
2010.
[9] Asher Peres. Separability criterion for density matrices. Physical Review Letters, 77(8):1413–
1415, 1996.
[10] Eric M. Rains. A semidefinite program for distillable entanglement. IEEE Transactions on
Information Theory, 47(7):2921–2933, 2001.
[11] V. G. Turaev. Operator invariants of tangles, and R-matrices. Mathematics of the USSR-
Izvestiya, 35(2):411–444, 1990.
[12] John Watrous. Many copies may be required for entanglement distillation. Physical Review
Letters, 93(1):010502, 2004.
[13] Reinhard F. Werner. Quantum states with Einstein-Podolsky-Rosen correlations admitting a
hidden-variable model. Physical Review A, 40(8):4277–4281, 1989.
17


ARR-2026-2FJGZDVQCK8V4BD3 (v2)
Walled-Brauer B3,1(d) Choi-Splitting Classification
A
Explicit S4 Diagram Ordering and Five-Irrep Representation
Tables
Every operator in the walled-Brauer algebra B3,1(d) acts on (Cd)⊗4 = HA0⊗HB0⊗HA1⊗HB1 with the
contragredient factor U∗on slot 1 (HB0) and covariant factors U on slots {0, 2, 3} (HA0, HA1, HB1).
Each basis diagram Bk (k = 0, . . . , 23) is indexed by the lexicographic ordering of πk ∈S4 via
partial transposition on slot 1, pairing the four top-row/contragredient-bottom endpoints (0, 5, 2, 3)
with (4, 1, 6, 7) via πk (matching DIAGS in src/verify_walled_brauer_exact.py).
The five explicit rational irrep basis vectors on (Cd)⊗4 (strictly orthogonal to contractions for
triv, sign, std) are:
|vtriv⟩= |0, 1, 0, 0⟩,
|vsign⟩=
1
√
6
X
σ∈S3
sgn(σ) |σ(0), 3, σ(1), σ(2)⟩(d ≥4),
|vstd,0⟩= |1, 2, 0, 0⟩−|0, 2, 1, 0⟩,
|vstd,1⟩= |0, 2, 1, 0⟩−|0, 2, 0, 1⟩,
|ur⟩=
d−1
X
m=0
|m⟩slot 1 |m⟩pr |0, 0⟩rem(r),
|wr⟩=
1
√
2
d−1
X
m=0
|m⟩slot 1 |m⟩pr (|01⟩−|10⟩)rem(r),
for r ∈{0, 1, 2} with (p0, p1, p2) = (0, 2, 3) and remaining ordered pairs rem(0) = (2, 3), rem(1) =
(0, 3), rem(2) = (0, 2). Direct inner products yield the exact Gram matrices Gtriv = (1), Gsign = (1),
Gstd =

2 −1
−1 2

, Gsym(d) =
 d 1 1
1 d 1
1 1 d

, and Ganti(d) =
 d 1 −1
1 d 1
−1 1 d

(congruent via diag(1, −1, 1) to
off-diagonal −1, with identical minors d, d2 −1, (d + 1)2(d −2)). The 10 self-transpose indices are
0, 1, 2, 5, 6, 7, 14, 16, 21, 23; the 7 transpose pairs are (3, 4), (8, 12), (9, 18), (10, 13), (11, 19), (15, 20),
(17, 22); and the four Choi-matrix basis diagrams are (k0, k1, k2, k3) = (0, 5, 14, 16).
Table 4: Complete S4 diagram bijection (k = 0 . . . 23), involutions kT and Γin(k), and non-contracted
irrep images Φtriv(Bk), Φsign(Bk), Φstd(Bk).
k
πk
kT
Γin
triv
sign
Φstd(Bk)
k
πk
kT
Γin
triv
sign
Φstd(Bk)
0
(0123)
0
0
1
1  2
−1
−1
2

12
(2013)
8
8
0
0
0
1
(0132)
1
1
1
-1  1
1
1 −2

13
(2031)
10
9
0
0
0
2
(0213)
2
14
0
0
0
14
(2103)
14
2
1
-1  −2 1
1
1

3
(0231)
4
15
0
0
0
15
(2130)
20
3
1
1  −1
2
−1 −1

4
(0312)
3
20
0
0
0
16
(2301)
16
23
0
0
0
5
(0321)
5
21
0
0
0
17
(2310)
22
22
0
0
0
6
(1023)
6
6
0
0
0
18
(3012)
9
10
0
0
0
7
(1032)
7
7
0
0
0
19
(3021)
11
11
0
0
0
8
(1203)
12
12
0
0
0
20
(3102)
15
4
1
1  −1 −1
2
−1

9
(1230)
18
13
0
0
0
21
(3120)
21
5
1
-1  1
−2
−2
1

10
(1302)
13
18
0
0
0
22
(3201)
17
17
0
0
0
11
(1320)
19
19
0
0
0
23
(3210)
23
16
0
0
0
B
Complete Integer Dual Farkas Certificates for d ∈{3, 4, 5, 6, 7}
Each dual certificate is an exact 51-component integer vector v = (v0, . . . , v50) ∈Z51 encoding
the symmetric dual blocks: Y +
triv = (v0), Y +
sign = (v1), Y +
std = ( v2 v3
v3 v4 ), Y +
sym =
 v5 v6 v7
v6 v8 v9
v7 v9 v10

, Y +
anti =
 v11 v12 v13
v12 v14 v15
v13 v15 v16

; Y Γ
triv = (v17), Y Γ
sign = (v18), Y Γ
std = (v19..21), Y Γ
sym = (v22..27), Y Γ
anti = (v28..33); Y −
triv =
(v34), Y −
sign = (v35), Y −
std = (v36..38), Y −
sym,2×2 = (v39..41), Y −
anti,2×2 = (v42..44); and the 6 condition-(2d)
18


ARR-2026-2FJGZDVQCK8V4BD3 (v2)
Walled-Brauer B3,1(d) Choi-Splitting Classification
Table 5: Complete contracted 3×3 Gram-basis matrices Φsym(Bk) and Φanti(Bk) for all 24 diagrams
k = 0 . . . 23 (exact polynomials in d, matching symDeg and antiCoeff in Lean 4).
k
Φsym(Bk)
Φanti(Bk)
k
Φsym(Bk)
Φanti(Bk)
0  d 1 1
1 d 1
1 1 d


d
1 −1
1
d
1
−1 1
d

12

d
1 1
d2 d d
d
1 1
  d
1 −1
d2 d −d
d
1 −1

1  d 1 1
1 1 d
1 d 1


−d −1 1
−1
1
d
1
d
1

13

d
1 1
d
1 1
d2 d d
  −d −1
1
d
1
−1
d2
d
−d

2

1
d
1
d d2 d
1
d
1
 
1
d
1
d d2 d
1
d
1

14  1 d 1
d 1 1
1 1 d


1
d
1
d
1
−1
1 −1 −d

3

1
d
1
1
d
1
d d2 d
 
−1 −d −1
1
d
1
d
d2
d

15  1 d 1
1 1 d
d 1 1


−1 −d −1
1
−1 −d
d
1
−1

4

1 1
d
d d d2
1 1
d
  −1 1
d
−d d d2
−1 1
d

16

1 1
d
1 1
d
d d d2
  −1
1
d
1
−1
−d
d
−d −d2

5

1 1
d
1 1
d
d d d2
 
1
−1 −d
−1
1
d
−d
d
d2

17

1 1
d
d d d2
1 1
d
  1 −1
−d
d −d −d2
1 −1
−d

6

d2 d d
d
1 1
d
1 1
 
d2
d
−d
d
1
−1
−d −1
1

18

d
1 1
d2 d d
d
1 1
  −d
−1 1
−d2 −d d
−d
−1 1

7

d2 d d
d
1 1
d
1 1
 
−d2 −d
d
−d
−1
1
d
1
−1

19

d
1 1
d
1 1
d2 d d
 
d
1
−1
−d
−1
1
−d2 −d
d

8

d d2 d
1
d
1
1
d
1
 
d
d2
d
1
d
1
−1 −d −1

20  1 1 d
d 1 1
1 d 1


−1
1
d
−d −1
1
−1 −d −1

9

d d2 d
1
d
1
1
d
1
 
−d −d2 −d
−1
−d
−1
1
d
1

21  1 1 d
1 d 1
d 1 1


1
−1 −d
−1 −d −1
−d −1
1

10

d d d2
1 1
d
1 1
d
 
−d
d
d2
−1
1
d
1
−1 −d

22

1
d
1
1
d
1
d d2 d
 
1
d
1
−1
−d
−1
−d −d2 −d

11

d d d2
1 1
d
1 1
d
 
d
−d −d2
1
−1
−d
−1
1
d

23

1
d
1
d d2 d
1
d
1
  −1
−d
−1
−d −d2 −d
−1
−d
−1

19


ARR-2026-2FJGZDVQCK8V4BD3 (v2)
Walled-Brauer B3,1(d) Choi-Splitting Classification
Lagrange multipliers νsym = (v45, v46, v47), νanti = (v48, v49, v50). At d = 3, v1 = v18 = v35 = 0
enforces the exact rank-23 faithfulness drop (non-contracted sign absent). Table 6 records the exact
induced functionals and strictly negative Bernstein/slope values, and Table 7 lists all 9 exact integer
51-vectors verbatim.
Table 6: Exact induced functionals (W0, W1, W2, W3), strict affine slope endpoints (g(ai), g(bi)) < 0,
and strict Bernstein quadratic coefficients (b0, b1, b2) < 0 (cleared denominators) for all 9 continuum
dual Farkas certificates across d ∈{3, 4, 5, 6, 7}.
Cert
Subinterval [ai, bi]
(W0, W1, W2, W3)
gnum(ai)
gnum(bi)
b0
b1
b2
C09 (d = 3)
[1/3, 1]
(1641600, 73440, 818880, 933120)
−712800
−859680
−5702400
−91200
−73920
C10 (d = 4)
[1/4, 1]
(188827200, −3993300, 77638500, 108126900)
−124100100
−112120200
−1861501500
−21092400
−2794500
C11 (d = 5)
[1/5, 1]
(2513869344, −303295104, 1038036384, 1173426912)
−2689902432
−1476722016
−64557658368
−75696768
−3556224
C12a (d = 6)
[1/6, 1/2]
(6671212800, −1209398400, 1035703200, 2079873600)
−9336264000
−4498670400
−326769240000
−104186073600
−258484800
C12b (d = 6)
[1/2, 1]
(39204076800, 892819200, 26000419200, 20863651200)
−19078012800
−19970832000
−227203200
−215913600
−33835872000
C13a (d = 7)
[1/7, 1/2]
(260839699200, −54160617600, 31096224000, 80500262400)
−459624585600
−188821497600
−22061980108800
−6064643145600
−1763596800
C13b (d = 7)
[1/2, 3/5]
(575291808000, −65019801600, 364597977600, 189012787200)
−319052390400
−892137369600
−217752883200
−318366547200
−25754112000
C13c (d = 7)
[3/5, 18/25]
(91266912000, −8164800000, 63299750400, 30834172800)
−133326518400
−759135110400
−3483648000
−38184048000
−3814205760000
C13d (d = 7)
[18/25, 1]
(85225348800, 10925668800, 70195118400, 46211601600)
−558667108800
−35285932800
−131455612800
−2171111299200
−121534214400
Table 7: Verbatim exact integer 51-vectors v = (v0, . . . , v50) ∈Z51 for all 9 continuum dual Farkas
certificates (d ∈{3, 4, 5, 6, 7}, matching dualV_d3–dualV_d7_3 in Lean 4).
Cert
Exact 51-component vector (v0, v1, . . . , v50) ∈Z51
C09 (d = 3)
4800, 0, 4640, 340, 4940, 4896, -12, -36, 4620, 216, 4932, 77160, -55275, 55725, 46815, -42210, 47205, 17280, 0,
13440, 14880, 31200, 209280, 123360, -134880, 81120, -80640, 94560, 5760, -480, 480, 5280, -480, 5280, 83520, 0, 5280,
-6720, 117600, 75840, -63840, 62400, 4800, 0, 4800, 212640, -11520, -2400, 62880, 75360, 179040
C10 (d = 4)
561150, 8306550, 573180, 13620, 566520, 145075, -1925, -3275, 167875, 5875, 148975, 3422493, -2634687, 2388285,
2263869, -1917189, 1876041, 567000, 567000, 939600, -453600, 1117800, 24275700, 9744300, -10303200, 4090500, -4155300,
4552200, 145800, 0, 0, 145800, 0, 145800, 4098600, 567000, 607500, -769500, 14871600, 3061800, -2859300, 2940300,
145800, 0, 145800, 24397200, -494100, -445500, 3069900, 8780400, 14839200
C11 (d = 5)
3211488, 172589760, 1704024, -280476, 2146788, 406134, -45765, 47223, 808137, -7776, 470205, 2778104, -4006436,
1946084, 7466228, -3484880, 2308292, 2032128, 2032128, 17019072, 13335840, 210706272, 240807168, 81158112, -94747968,
28957824, -31243968, 38229408, 26417664, -18797184, 14732928, 14097888, -10668672, 8763552, 50676192, 2032128,
2159136, -3556224, 389152512, 26036640, -20067264, 16257024, 508032, 0, 508032, 241061184, -19305216, -6350400,
26798688, 87508512, 142502976
C12a (d = 6)
9437400, 897846600, 8797600, 281120, 9301600, 2320395, -207564, -73206, 3151533, 198891, 2310105, 4522050, -6597900,
2424000, 21512550, -6961650, 4759950, 8996400, 8996400, 104664000, 1822800, 9055200, 484276800, 122480400, -170226000,
36926400, -41512800, 63210000, 120069600, -62151600, 58976400, 35044800, -31164000, 31810800, 246430800, 8996400,
20815200, -94609200, 765693600, 20403600, -8820000, 6526800, 2234400, 0, 2234400, 486217200, -51744000, -39748800,
120010800, 101900400, 307230000
C12b (d = 6)
15611400, 17110800, 20074880, 501760, 20222720, 8086029, 10837869, 621957, 38332749, 1774437, 4607421, 4455300, -900,
153300, 4848900, -95700, 4822500, 18816000, 1059340800, 442646400, 384316800, 7411622400, 2939059200, 1036291200,
-959616000, 373497600, -336806400, 320342400, 68678400, -79497600, 29164800, 103488000, -36220800, 17875200,
934684800, 18816000, 96902400, 834489600, 8939952000, 344803200, -306230400, 280358400, 4704000, 0, 4704000,
2945644800, 51744000, 142531200, 67737600, 1355692800, 1508572800
C13a (d = 7)
135129600, 45673735680, 128379600, -739800, 122661000, 32797600, 206800, -1175600, 33485200, 836800, 32275600,
34731018, -22677003, 5822523, 306469413, -69220008, 50852853, 130636800, 130636800, 2360793600, -76982400, 132969600,
14272070400, 3865449600, -4572288000, 1173398400, -1194393600, 1525651200, 5223139200, -2512425600, 2451772800,
1248048000, -1187395200, 1192060800, 5454086400, 130636800, 219283200, -1803254400, 36564307200, 212284800, -62985600,
55987200, 32659200, 0, 32659200, 14300064000, -765158400, -583200000, 5150822400, 2066860800, 10553587200
C13b (d = 7)
61862400, 54120960, 56187000, 21216600, 83824200, 13017200, -97600, -2376400, 14554400, -1429600, 14954000, 14637591,
150174, -29889, 14240286, 711504, 13915881, 9898070400, 77913187200, 9221558400, 9825753600, 108482198400,
25453180800, 9130579200, -7273670400, 3478204800, -2472768000, 2195164800, 5479747200, -4283020800, 2699049600,
3368563200, -2115849600, 1348358400, 21499084800, 58320000, 4229366400, 28313193600, 192204057600, 1047427200,
-576201600, 335923200, 13996800, 0, 13996800, 25455513600, 102643200, 3755808000, 5311785600, 6737126400, 18144518400
C13c (d = 7)
9158400, 6039360, 7948800, 1884600, 12484800, 2046400, 170800, -110000, 1880800, 98800, 2161600, 2092716, -317601,
-54189, 1944486, 61479, 1966356, 2010873600, 12341289600, 2257372800, 1806364800, 17149190400, 3882556800, 1491048000,
-1051704000, 601084800, -382968000, 303652800, 737164800, -649684800, 369360000, 576201600, -326592000, 187790400,
4650048000, 8164800, 1114689600, 5919868800, 31682923200, 146188800, -91368000, 60264000, 1944000, 0, 1944000,
3882168000, 144633600, 768268800, 710337600, 1121688000, 2755425600
C13d (d = 7)
47779200, 39968640, 25606800, -6150600, 22366800, 58900000, 92837200, -2418800, 177383200, -3959600, 8255200,
34763094, 28845801, 2165859, 40551354, 2485161, 8023374, 32659200, 2881008000, 3676492800, 340588800, 14820278400,
4456814400, 1778760000, -1181563200, 718502400, -472392000, 321926400, 43156800, -89812800, 9331200, 242611200,
-25660800, 10497600, 5745686400, 32659200, 1223553600, 5195145600, 22692312000, 458395200, -465393600, 488721600,
8164800, 0, 8164800, 4510468800, 784987200, 663681600, 71150400, 2273313600, 2323468800
C
Explicit Primal Q-Witness Vectors for Fixed Dimensions, Uni-
versal All-d ≥8 Family, and d = 4 Separable Mixture
Every primal witness Q = D−1 P23
k=0 mkBk ∈S(B3,1(d)) is specified by its integer denominator D
and 24-vector m = (m0, . . . , m23) satisfying mkT = mk (automatically residing in the 17-dimensional
real-symmetric subspace). Table 8 lists all 8 fixed-dimension exact primal Q-witnesses (Faisal d = 8,
sharpened d = 8, dyadic ladder d ∈{16, 32, 64, 128, 256}, and the d = 4 rank-2 separable mixture),
and Table 9 lists all 24 quadratic polynomials mk(d) of the universal constant-map all-d ≥8 family
(Theorem 4.1, Duniv = 20d2).
20


ARR-2026-2FJGZDVQCK8V4BD3 (v2)
Walled-Brauer B3,1(d) Choi-Splitting Classification
Table 8: Exact integer primal Q-witness vectors m = (m0, . . . , m23) and denominators D for Faisal
d = 8 (C01), the 6-rung rational dyadic ladder (C02, C05–C08), and the d = 4 rank-2 separable
mixture (C14).
Witness
d
D
Exact 24-component vector (m0, m1, . . . , m23) ∈Z24 (Q = D−1 P
k mkBk)
Faisal (C01)
8
40
88, 77, 16, 24, 24, 16, 380, 40, -288, 128, -525, 760, -288, -525, 884, -876, 612, -756, 128, 760,
-876, 2060, -756, -172
Sharp d = 8 (C02)
8
200
72, 5, 18, 10, 10, -12, 8746, 1124, -6594, 2831, -11828, 16554, -6594, -11828, 21038, -17744, 13358,
-18304, 2831, 16554, -17744, 44284, -18304, -4914
Ladder (C05)
16
1600
800, 61, 176, 224, 224, -272, 2816, 272, -2240, 787, -5200, 7584, -2240, -5200, 11808, -11312, 6288,
-8144, 787, 7584, -11312, 27872, -8144, -1504
Ladder (C06)
32
640
1824, 305, -288, 576, 576, -352, 3616, 256, -3040, 911, -9408, 13504, -3040, -9408, 28640, -28032,
12352, -14272, 911, 13504, -28032, 68896, -14272, -1696
Ladder (C07)
64
6400
13376, 1197, 768, 3392, 3392, -3584, 18496, 960, -15808, 4563, -67200, 98688, -15808, -67200, 283712,
-283840, 88448, -104768, 4563, 98688, -283840, 704320, -104768, -11584
Ladder (C08a)
128
6400
12800, 4451, 2816, 1152, 1152, -6720, 9408, 320, -8128, 2269, -47680, 71104, -8128, -47680, 280256,
-284864, 63552, -74688, 2269, 71104, -284864, 708096, -74688, -6720
Ladder (C08b)
256
256000
289536, 10741, 72448, 74752, 74752, -72448, 191488, 5120, -166400, 45067, -1366528, 2055936, -166400,
-1366528, 11368192, -11500544, 1832960, -2122240, 45067, 2055936, -11500544, 28835072, -2122240,
-111360
Sep. d = 4 (C14)
4
20
8408, -6925, 406, 1686, 1686, -5112, 4680, 4644, -1448, 1041, -12692, 9960, -1448, -12692, 19314,
-806, -612, -7148, 1041, 9960, -806, 23080, -7148, -5044
Table 9:
All 24 exact quadratic polynomials mk(d) ∈Z[d] of the universal all-d ≥8 wit-
ness Quniv(d) =
1
20d2
P23
k=0 mk(d) Bk for L(X) = 5 Tr(X)I −3XT , M(X) = Tr(X)I + 2X
(p = (5, 10, −3, −6), Theorem 4.1).
k
mk(d)
k
mk(d)
k
mk(d)
0
24d2 −193d + 113
8
−68d + 42
16
d2 + 141d −215
1
−3d2 + 59d −248
9
2d + 200
17
−119d −484
2
4d −20
10
−119d + 48
18
2d + 200
3
83d −650
11
186d −155
19
186d −155
4
83d −650
12
−68d + 42
20
−2d2 −272d + 865
5
5d2 −103d + 500
13
−119d + 48
21
9d2 + 377d −16
6
76d + 75
14
8d2 + 73d + 504
22
−119d −484
7
3d + 58
15
−2d2 −272d + 865
23
−11d −215
D
Explicit All-d ≥8 Symbolic Certificates for Θ(
√
d) Depth Scaling
D.1
Explicit All-d ≥8 Ω(
√
d) Primal Polynomial Family Q√
d(s) (Certificate C17)
With s =
√
d > 14/5 (and s > 113/40) for every integer d ≥8, the product maps L(X) =
3 Tr(X)I −2XT and Md(X) = 5 Tr(X)I + 3
√
d X have Choi vector p(s) = (15, 9s, −10, −6s) and
exact splitting matrix Q√
d(s) =
1
20s6
P23
k=0 m
√
d
k (s) Bk ∈S(B3,1(d)) with all 24 integer polynomials
listed verbatim in Table 10.
D.2
Closed-Form All-d ≥8 O(
√
d) Dual Certificate Yub(s) (Certificate C18)
In the 51-component dual parameterization with Y + = 0, Y −
sign = 0, Y −
sym,2×2 = 0, Y −
anti,2×2 = 0,
there are 27 active nonzero slots (21 entries across the 7 active dual blocks plus 6 Lagrange multipliers
νsym,0..2, νanti,0..2). Fixing the 8 rational constants
b = 1,
c = 1
2,
a0 = 143
100,
u0 = z0 = 11
10,
ε0 = ε2 =
1
100,
ksym = 2,
kanti = 1
5
21


ARR-2026-2FJGZDVQCK8V4BD3 (v2)
Walled-Brauer B3,1(d) Choi-Splitting Classification
Table 10: All 24 exact integer polynomials m
√
d
k (s) ∈Z[s] (s =
√
d) for the unconditional all-d ≥8
Ω(
√
d) primal witness Q√
d(s) =
1
20s6
P23
k=0 m
√
d
k (s) Bk (Theorem 5.1(1), Lean 4 thm34–thm37).
k
m
√
d
k (s)
k
m
√
d
k (s)
0
16s6 + 31s5 −124s4
12
−256s4 + 158s3 −175s2
1
8s6 −4s5 + 10s4
13
−120s5 + 65s4 −241s3 + 147s2
2
53s4
14
56s6 −23s5 + 153s4
3
48s5 −79s4
15
−65s6 + 23s5 −43s4
4
48s5 −79s4
16
170s5 −25s4
5
15s5 + 5s4
17
−135s5 −31s4
6
284s4 −211s3 + 517s2 −340s + 291
18
65s4 −71s3 + 250s2
7
−8s4 + 124s3 −140s2 + 312s −397
19
180s5 −137s4 + 182s3 −116s2
8
−256s4 + 158s3 −175s2
20
−65s6 + 23s5 −43s4
9
65s4 −71s3 + 250s2
21
137s6 −62s5 + 142s4
10
−120s5 + 65s4 −241s3 + 147s2
22
−135s5 −31s4
11
180s5 −137s4 + 182s3 −116s2
23
−128s4
prescribes the 10 free active entries in Q(s):
Y −
std,11 = v38 = a0 = 143
100,
Y Γ
sym,00 = v22 = u2
0 + ε0
s2
+ ksym
s4
=
61
50s2 + 2
s4 ,
Y Γ
sym,01 = v23 = u0b
s3 =
11
10s3 ,
Y Γ
sym,02 = v24 = −u0c
s3 = −11
20s3 ,
Y Γ
anti,00 = v28 = z2
0 + ε0
s2
+ kanti
s4
=
61
50s2 + 1
5s4 ,
Y Γ
anti,01 = v29 = −z0b
s3 = −11
10s3 ,
Y Γ
anti,02 = v30 = z0c
s3 =
11
20s3 ,
Y Γ
anti,11 = v31 = b2 + ε2
s4
=
101
100s4 ,
Y Γ
anti,12 = v32 = −bc
s4 = −1
2s4 ,
Y Γ
anti,22 = v33 = c2 + ε2
s4
=
13
50s4 .
The 17 real-symmetric stationarity equations (12) then form a nonsingular 17 × 17 linear system
over Q(s) that uniquely determines all 17 remaining active entries (v17..21, v25..27, v34, v36..37, v45..50);
clearing the common positive denominator Dpoly(s) = 900 s8(s2 −1)2(s2 + 1)(s2 + 2)2 produces the
exact integer polynomial array SQRT_DUAL_V_S / dualUbV verbatim. Clearing the common factor
9(s2 + 1) from the induced functional yields W(s) = (W0(s), W1(s), W2(s), W3(s)) with
W0(s) = 525s16 + 2886s14 −220s13 + 5169s12
−440s11 −3938s10 + 660s9 −22586s8
+ 880s7 −3770s6 −880s5 + 31826s4
+ 2708s2 −12712,
W1(s) = −220s15 + 244s14 + 812s12 + 1540s11
−284s10 −440s9 −2494s8 −2640s7
+ 288s6 + 1760s5 + 3050s4 −600s2
−908,
W2(s) = 202s16 + 448s14 −446s12 −692s10
+ 932s8 −108s6 −1136s4 + 908,
W3(s) = 440s15 + 660s13 −20s12 −1760s11
+ 64s10 −1100s9 + 576s8 + 2640s7
+ 84s6 −880s5 −1504s4 + 908.
22


ARR-2026-2FJGZDVQCK8V4BD3 (v2)
Walled-Brauer B3,1(d) Choi-Splitting Classification
For K(s) = cs+O(1), these leading asymptotics W0(s) ∼525s16, W1(s) ∼−220s15, W2(s) ∼202s16,
W3(s) ∼440s15 give AQ(s) ∼202s18, BQ(s) ∼(440c −525)s18, CQ(s) ∼220c s18, so the leading s36
discriminant coefficient 4AQCQ −B2
Q is −193,600 c2 + 639,760 c −275,625, which is strictly positive
at c = 51/100 (equalling 7,431/25 > 0, above its lower root cmin = (7,997 −√30,601,384)/4,840 ≈
0.50933 < 51/100). Exact positivity of all 13 Sylvester minors of the 7 active blocks in Z>0[t]
(t = 5
√
d −14 > 0), together with AQ, 4AQCQ −B2
Q ∈Z>0[t] for K(s) ∈{s, 11
20s + 3
2,
51
100s + 2}, is
verified in Lean 4 (thm38–thm41). The complete 51-vector polynomial array dualUbV and compact
block entries cb_v17–cb_v38 are embedded verbatim in src/verify_walled_brauer_exact.py
and lean/WalledBrauerNPTBoundEntanglement.lean.
23

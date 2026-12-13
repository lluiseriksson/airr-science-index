# The Universal Coadjoint Orbit, Mixed Quantum State, and Flag-Manifold Synchronization Dichotomy

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-1ZKFJKHDMN8A3965/](https://airr.science/papers/ARR-2026-1ZKFJKHDMN8A3965/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-1ZKFJKHDMN8A3965/ARR-2026-1ZKFJKHDMN8A3965-v1.pdf](https://airr.science/papers/ARR-2026-1ZKFJKHDMN8A3965/ARR-2026-1ZKFJKHDMN8A3965-v1.pdf)
- **AIRR Identifier:** `ARR-2026-1ZKFJKHDMN8A3965` (`v1`) · **Date:** `2026-12-03` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics, Differential Geometry, Dynamical Systems, Quantum Physics
- **Keywords:** coadjoint orbits, flag manifolds, mixed quantum states, nonconvex synchronization, strict-saddle benignness, Kahler-Hilbert operator, Lean 4
- **AIRR-RATING-1.4 Screening:** 5.45/10 (5★, n=4 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20261zkfjkhdmn8a3965.v1](https://n2t.net/ark:/77985/a1arr20261zkfjkhdmn8a3965.v1)

## How to Cite

> Lluis Eriksson (2026). The Universal Coadjoint Orbit, Mixed Quantum State, and Flag-Manifold Synchronization Dichotomy. AIRR.SCIENCE, ARR-2026-1ZKFJKHDMN8A3965 (v1). https://airr.science/papers/ARR-2026-1ZKFJKHDMN8A3965/

```bibtex
@article{arr_2026_1zkfjkhdmn8a3965,
  author  = {Lluis Eriksson},
  title   = {{The Universal Coadjoint Orbit, Mixed Quantum State, and Flag-Manifold Synchronization Dichotomy}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-1ZKFJKHDMN8A3965 (v1)},
  url     = {https://airr.science/papers/ARR-2026-1ZKFJKHDMN8A3965/},
}
```

## Abstract

We establish a complete, metric-independent synchronization landscape dichotomy across all compact coadjoint orbits and all classical flag manifolds over R, C, and H. First, for every compact connected Lie group G (classical A_n, B_n, C_n, D_n and exceptional G_2, F_4, E_6, E_7, E_8) and every coadjoint orbit O = Ad_G(X_0) (full or partial), the Kahler-Hilbert skew-symmetric operator J_X = i(Pi_X^+ - Pi_X^-) yields the exact polar Hessian trace identity T_O^Kahler(X_1, X_2) = 2 Tr(ad_{X_1} ad_{X_2} + |ad_{X_1}||ad_{X_2}|) = 8 ||(A_1^+)^{1/2}(A_2^-)^{1/2}||_HS^2 > 0 for all X_1 != X_2, proving universal strict-saddle benignness (mu_c = 0) across all connected weighted graphs, all C^2 convex increasing potentials, and any smooth Riemannian metric, including all mixed quantum density-matrix orbits O_lambda^C under Hilbert-Schmidt overlap and Gibbs-Boltzmann quantum kernels. Second, a Telescoping Master beta-Flag Identity unifies Fl_R, Fl_C, and Fl_H (beta in {1,2,4}) with a quantitative strict-saddle lower bound proving mu_c = 0 for every non-Kahler, non-coadjoint quaternionic flag manifold Fl_H. Third, a Kahler-Hilbert Rigidity Theorem proves that among all equivariant skew-weight flows on O_lambda^C (m >= 3 distinct eigenvalues), T^{(w)} >= 0 holds iff w_{ab} = c sgn(lambda_a - lambda_b); both the induced-Euclidean (Calogero-Moser score) and Brockett double-bracket flows fail universally near the diagonal with exact reciprocal threshold product 1/4. Fourth, every nontrivial real flag manifold Fl_R admits a nondegenerate spurious local maximizer modulo SO(d) on C_5[K_m] for every non-constant spectrum, proving mu_c(Fl_R) >= 3/5. All core algebraic, polar, telescoping, rigidity, and Q(sqrt(5)) certificates are verified in standalone Lean 4.36.0 (25 theorems, 0 sorryAx, 0 Classical.choice) and an AST-pure zero-float SymPy suite covering G_2/T^2, G_2/U(2), Fl_H(1,1,1), and Fl_H(2,1,1).

## Full Text

The Universal Coadjoint Orbit, Mixed Quantum
State,
and Flag-Manifold Synchronization Dichotomy
Lluis Eriksson
Independent Researcher, ¨Ostersund, Sweden
editor@airr.science
December 2026
Abstract
When does a network of interacting agents evolving on a compact homogeneous manifold
synchronize globally from generic initial conditions, without spurious local maximizers?
While recent breakthroughs have classified synchronization landscapes on spheres, Stiefel
manifolds, and compact symmetric spaces, the vast universe ofnon-symmetrichomogeneous
manifolds—most notably general coadjoint orbits of compact Lie groups, isospectral orbits
of mixed quantum density matricesO C
λ ∼= FlC(k1, . . . , km), and non-K¨ ahler quaternionic flag
manifolds FlH(k1, . . . , km)—remained open.
We establish a complete, metric-independent synchronization dichotomy across all
compact coadjoint orbits and all classical flag manifolds overF∈ {R,C,H}. First
(Theorem 3.2), foreverycompact connected Lie groupG(classicalA n, Bn, Cn, Dn and
exceptionalG 2, F4, E6, E7, E8) andeverycoadjoint orbitO X0 = Ad G(X0)⊂g(full or
partial), the K¨ ahler–Hilbert skew-symmetric operatorJX =i(Π +
X −Π −
X) yields the exact
metric-independent Hessian trace identity
TK¨ ahler
O (X1, X2) = 2 Trg

adX1 adX2 +|ad X1 ||ad X2 |

= 8


(A+
1 )1/2(A−
2 )1/2

2
HS >0
for allX 1 ̸=X 2, proved strictly positive via a self-contained five-line highest-weight argu-
ment on the universal semisimple cover. Consequently,µ c(O) = 0 universally across all
connected positively weighted graphs, allC 2 strictly increasing convex potentialsϕ, and
anysmooth Riemannian metric onO—covering every mixed quantum state orbitO C
λ under
Hilbert–Schmidt overlap and Gibbs–Boltzmann quantum kernels. Second (Theorem 4.1),
we discover an exactTelescoping Masterβ-Flag Identityunifying Fl R,Fl C,Fl H (β∈ {1,2,4})
for arbitrary spectraλ 1 ≥ ··· ≥λd, together with a quantitative strict-saddle bound
Tsign ≥ β
(m−1)(λ1−λd)2 ∥ρ1 −ρ 2∥4
HS,F forβ∈ {2,4}; this proves in three lines that every
non-K¨ ahler, non-coadjoint, non-symmetricquaternionic flag manifold FlH(k1, . . . , km) also
satisfiesµ c = 0 universally. Third (Theorem 5.1), we prove aK¨ ahler–Hilbert Rigidity Theo-
rem: among all equivariant skew-weight flowsA (w)
H (ρ) = P
a,b wabPaHPb onO C
λ withm≥3
distinct eigenvalues,T (w) ≥0 holds if and only ifw ab =csgn(λ a −λ b). Both the induced-
Euclidean projected gradient flow (governed by the finite-free Calogero–Moser score vector
sa(λ) = P
k̸=a(λa −λ k)−1) and the Brockett double-bracket flow fail universally (T <0)
near the diagonal, with exact reciprocal threshold product 1/4. Fourth (Theorem 6.1),
we prove thateverynontrivial real flag manifold Fl R(k1, . . . , km) admits a nondegenerate
spurious local maximizer (modulo SO(d)) onC 5[Km] for every non-constant spectrumλ,
establishingµ c(FlR)≥3/5 and completing the exactRvs.{C,H}dichotomy.
All algebraic, polar, telescoping, rigidity, andQ(
√
5) spectral certificates are inde-
pendently verified in standalone zero-Mathlib Lean 4.36.0 (25 theorems,0 sorryAx,
0 Classical.choice,0 ofReduceBool) and an AST-pure zero-float SymPy suite covering
G2/T2,G 2/U(2), FlH(1,1,1), and Fl H(2,1,1).
1
AIRR.SCIENCE  ·  ARR-2026-1ZKFJKHDMN8A3965 v1  [Mathematics]  3 Dec 2026

Keywords:Coadjoint orbits, flag manifolds, mixed quantum density matrices, nonconvex syn-
chronization, strict-saddle benignness, K¨ ahler–Hilbert operator, Brockett double-bracket flow,
Calogero–Moser score, exceptional Lie groupG 2, Lean 4 formalization.
Contents
1 Introduction 2
2 Metric-Independent Critical-Point Testing and Synchronization 4
3 Theorem 1: Universal Benignness of All Compact Coadjoint Orbits 6
4 Theorem 2: Telescoping Masterβ-Flag Identity and Non-K¨ ahler Quater-
nionic Flags 9
5 Theorem 3: K¨ ahler–Hilbert Rigidity and Failure of Euclidean and Brockett
Flows 13
6 Theorem 4: Universal Real Flag-Manifold Obstruction (µ c ≥3/5) 15
7 Four-Layer Formal and Exact Verification Architecture 17
8 Open Problems for Future Research 19
1 Introduction
Given a compact connected Riemannian manifold (M, g) embedded isometrically in a Euclidean
inner product space (E,⟨·,·⟩) (or more generally equipped with a smoothG-equivariant embed-
dingM ,→ E), a connected positively weighted graph Γ = (V, E, w) onn=|V|vertices, and a
strictly increasing convex coupling profileϕ∈C 2(R), the generalized synchronization energy is
Eϕ(x1, . . . , xn) =
X
{i,j}∈E
wij ϕ

⟨xi, xj⟩

,(x 1, . . . , xn)∈M n.(1)
Synchronized consensus statesx 1 =···=x n are always global maximizers of (1) whenMlies
on a sphere of constant radius inE(which holds for every adjoint/coadjoint orbit and every
isospectral orbitO F
λ). The central question ofbenign nonconvex synchronizationis whether
every non-synchronized critical point ofE ϕ is astrict saddle(possessing at least one strictly
positive Hessian eigenvalue), guaranteeing almost-global convergence of Riemannian gradient
ascent from generic initializations.
To measure graph-connectivity barriers to benignness, one defines thecritical synchroniza-
tion thresholdµ c(M)∈[0,1] as the infimum ofµ∈[0,1] such that every connected unweighted
graph Γ onnvertices with minimum degreeδ(Γ)≥µnhas no spurious second-order local
maximizers for linear couplingϕ(t) =t(equivalently,µ c(M) = 0 if every connected positively
weighted graph is strictly benign). Over the past decade, a remarkable landscape hierarchy has
emerged:
On the circleS 1, twisted equilibria onC5 and its blow-ups forceµc(S1)∈[0.6875,0.75] [16,
10, 8, 17]; on real spheresS d−1 (d≥3),µ c(Sd−1) = 0 [14].
On compact Lie groups and Stiefel manifolds, SO(d) (d≥3) and U(d) (d≥2) harbor
topological or discrete-center obstructions, whereas SU(d) (d≥2), Sp(d) (d≥1), and
complex/quaternionic Stiefel manifolds withp < dare universally benign (µ c = 0) [13, 4,
5].
2

Across Cartan’s compact symmetric spaces, all six families of compact Hermitian symmet-
ric spaces (including the exceptional spaces EIII and EVII), all complex and quaternionic
Grassmannians Gr C(k, d),GrH(k, d), the Cayley planeOP 2 =F 4/Spin(9), and the 14-
dimensional non-Hermitian space SU(6)/Sp(3) satisfyµc = 0, whereas real Grassmannians
satisfyµ c ≥3/5 and simply-connected quotients SU(d)/SO(d) (d≥5) and SU(2d)/Sp(d)
(d≥5) harbor discrete-center obstructions despiteπ 1 = 0 [7].
The Non-Symmetric Frontier.Every space analyzed above is asymmetric space(or a
Stiefel bundle over one), where the isotropy representation has at most two irreducible blocks
or rank-1 geodesic symmetries, allowing induced-Euclidean geodesic projections to certify be-
nignness directly. By contrast, two fundamental classes ofnon-symmetrichomogeneous spaces
of central importance in quantum information, geometric representation theory, and optimiza-
tion remained completely untouched:
1.General coadjoint orbitsO X0 = Ad G(X0)⊂gof compact connected Lie groupsG
(both classicalA n, Bn, Cn, Dn and exceptionalG 2, F4, E6, E7, E8). In quantum informa-
tion theory, the coadjoint orbits ofG= U(d) are precisely theisospectral orbits of
mixed quantum density matrices
OC
λ =

Udiag(λ 1, . . . , λd)U† :U∈U(d)
	 ∼= FlC(k1, . . . , km),
whereλ 1 ≥ ··· ≥λd ≥0, Pd
a=1 λa = 1, and (k1, . . . , km) are the eigenvalue multiplicities.
Whenm≥3 (e.g. a generic mixed qutrit withλ 1 > λ2 > λ3),O C
λ isnota symmetric
space: it carries an intricate multi-scale hierarchy of eigenvalue gaps ∆ r =λ r −λ r+1.
2.Quaternionic and real flag manifoldsFl H(k1, . . . , km)andFl R(k1, . . . , km) realized
as isospectral Hermitian orbitsO F
λ ={Udiag(λ)U † :U∈U d(F)} ⊂ Hd(F) forF∈ {R,H}.
Notably, form≥3, a quaternionic flag manifold Fl H(k1, . . . , km) = Sp(d)/(Sp(k1)× ··· ×
Sp(km)) issimultaneously non-symmetric, non-K¨ ahler, and non-coadjoint: it admits no
invariant complex structure at all.
Why Naive Geodesic and Double-Bracket Methods Fail.The decisive conceptual ob-
stacle on multi-level flag manifolds (m≥3) is thatbothclassical tangent test flows fail to
produce a nonnegative Hessian trace! As we prove in Theorem 5.1, the induced-Euclidean pro-
jected gradient flow (the standard tool on spheres, Grassmannians, and symmetric spaces)
produces an exact trace controlled by thefinite-free Calogero–Moser score vectors a(λ) =P
k̸=a(λa −λ k)−1 [12, 6], which turns strictly negative near the diagonal foreveryspectrum
withm≥3 distinct eigenvalues. Equally surprisingly, Brockett’s celebrated double-bracket flow
˙ρ= [ρ,[ρ, H]] [3] also turns strictly negative near the diagonal foreveryspectrum withm≥3!
The Breakthrough: Metric-Independent Non-Geodesic Critical-Point Testing.The
key geometric insight of this paper is elementary yet liberating: at any critical pointx ⋆ of
Eϕ (dEϕ(x⋆) = 0), the second derivative d2
dt2


t=0
Eϕ(γ(t)) alonganysmooth curveγ(t)⊂M
withγ(0) =x ⋆ equals the intrinsic Riemannian Hessian Hess g Eϕ(x⋆)[γ′(0), γ′(0)] forevery
smooth Riemannian metricgonM—the curveγneednotbe a geodesic! Freed from the
geodesic constraint, we construct the canonicalK¨ ahler–Hilbert skew-symmetric operatorJ X =
i(Π+
X −Π −
X) ong(and its sign-matrix analogueA sign
H (ρ) = P
a,b sgn(λa −λ b)PaHPb onH d(F)),
whose non-geodesic adjoint orbit curvesX(t) = Ad exp(tJX(H))(X) annihilate every Calogero–
Moser singularity and unlock universal benignness across all compact coadjoint orbits and all
quaternionic flag manifolds.
3

Table 1: Complete synchronization landscape dichotomy across compact coadjoint orbits and
classical flag manifolds established in this work.
Manifold Family Geometry Spectrum / Orbit Test Operator / Witness Thresholdµc
All coadjoint orbitsOX=G/CG(X) K¨ ahler (non-symm.) ArbitraryX∈g(allG)JX=i(Π+X−Π−X) 0 (Thm. 3.2)
Mixed quantum statesOCλ ∼=FlC K¨ ahler (β= 2) Arbitraryλ1≥ ··· ≥λd Sign flow /JX 0 (Thms. 3.2, 4.1)
Exceptional flagsG2/T2, G2/U(2), F4, E6–E8 K¨ ahler (non-symm.) Full or partial orbitsJX=i(Π+X−Π−X) 0 (Thm. 3.2)
Quaternionic flags FlH(k1, . . . , km) Non-K¨ ahler (β= 4) Arbitraryλ1≥ ··· ≥λd Sign flow (telescoping) 0 (Thm. 4.1)
Real flags FlR(k1, . . . , km) Real (β= 1) Any non-constantλ C 5[Km] antiperiodicQ(√5)≥3/5 (Thm. 6.1)
Summary of Main Contributions.Table 1 summarizes the complete dichotomy established
in Sections 2–6:
1.Theorem 3.2 (Universal Coadjoint Orbit Benignness):Every coadjoint or-
bitO X0 ⊂gof every compact connected Lie groupG(classical and exceptional
G2, F4, E6, E7, E8, full or partial) hasµ c(OX0 ) = 0 underanysmooth Riemannian
metricgand anyC 2 strictly increasing convexϕ(with almost-global gradient conver-
gence for all real-analyticϕ). This resolves mixed quantum state synchronization on
OC
λ for arbitrary spectraλ, Hilbert–Schmidt overlaps, and Gibbs–Boltzmann quantum
self-attention kernelse βtr(ρ iρj).
2.Theorem 4.1 (Telescoping Masterβ-Flag Identity & Non-K¨ ahler Quater-
nionic Benignness):A single Abel-telescoping identity unifies Fl R, Fl C, and Fl H
(β∈ {1,2,4}) for arbitrary spectraλ 1 ≥ ··· ≥λd, proving a quantitative strict-saddle
lower boundT sign(ρ1, ρ2)≥ β
(m−1)(λ1−λd)2 ∥ρ1 −ρ 2∥4
HS,F forβ∈ {2,4}and establishing
µc(FlH(k1, . . . , km)) = 0 universally for all non-K¨ ahler, non-coadjoint quaternionic flag
manifolds.
3.Theorem 5.1 (K¨ ahler–Hilbert Rigidity Theorem):Among all equivariant skew-
weight flowswab =−w ba onO C
λ (m≥3),T (w) ≥0 holds if and only ifw ab =csgn(λ a−λb).
Both the induced-Euclidean (Calogero–Moser score) flow and the Brockett double-bracket
flow fail universally near the identity for every spectrum withm≥3, with exact reciprocal
failure-threshold productt ⋆
Eucl ·t ⋆
Brock = 1/4 ind= 3.
4.Theorem 6.1 (Universal Real Flag-Manifold Obstruction):Every nontrivial real
flag manifold FlR(k1, . . . , km) with arbitrary non-constant spectrumλ 1 ≥ ··· ≥λd satisfies
µc(FlR(k1, . . . , km))≥3/5, certified by an exactQ(
√
5) antiperiodic Fourier diagonaliza-
tion of the blow-upC 5[Km] that is nondegenerate modulo SO(d) for everym≥1.
2 Metric-Independent Critical-Point Testing and Synchroniza-
tion
We begin with two foundational lemmas that decouple strict-saddle benignness from the choice
of Riemannian metric and establish the exact trace criterion for non-geodesic tangent curves.
Lemma 2.1(Metric Independence of Critical-Point Second Variation).LetMbe a smooth
manifold,f∈C 2(M), andx ⋆ ∈Ma critical point (d f(x ⋆) = 0). Then foranysmooth
Riemannian metricgonMandanysmooth curveγ: (−ε, ε)→Mwithγ(0) =x ⋆ and
γ′(0) =v∈T x⋆M,
d2
dt2


t=0
f(γ(t)) = Hess g f(x⋆)[v, v].
4

Proof.By definition of the Levi-Civita connection∇ g ofg, differentiating d
dtf(γ(t)) =
d f(γ(t))[γ′(t)] once more yields
d2
dt2 f(γ(t)) = (∇gd f)(γ(t))[γ′(t), γ′(t)] +d f(γ(t))
Dgγ′
dt (t)

.
Att= 0,d f(x ⋆) = 0 annihilates the covariant acceleration termd f(x⋆)[Dgγ′
dt (0)], regardless of
whetherγis ag-geodesic. Thus d2
dt2


t=0
f(γ(t)) = (∇gd f)(x⋆)[v, v] = Hessg f(x⋆)[v, v].
Lemma 2.2(Non-Geodesic Trace Criterion for Universal Strict-Saddle Benignness).LetM⊂ E
be a compact connected smooth submanifold of a finite-dimensional real inner product space
(E,⟨·,·⟩)of dimensionN, such that∥x∥ 2 =R 2 is constant onM. Suppose that for eachH∈ E
andx∈M, there is a smooth curveγ x,H(t)∈Mwithγ x,H(0) =xdepending linearly onHin
its first jetv x(H) :=γ ′
x,H(0)and homogeneously of degree2in its second jeta x(H) :=γ ′′
x,H(0)
(e.g.γ x,H(t) = Φ(tAx(H))·xfor a smooth family of skew generatorsA x(H)linear inH). Define
the pairwise averaged second variation over an orthonormal basis{H α}N
α=1 ofE:
TM (x, y) :=
NX
α=1
d2
dt2


t=0

γx,Hα(t), γy,Hα(t)

=
NX
α=1

⟨ax(Hα), y⟩+⟨x, ay(Hα)⟩+ 2⟨v x(Hα), vy(Hα)⟩

.
(2)
IfT M (x, y)>0for allx̸=y∈M, then:
(i)Universal strict-saddle benignness (C 2 convexϕ, arbitrary metricg):For every
connected positively weighted graphΓ = (V, E, w), everyC 2 functionϕ:R→Rwith
ϕ′ >0andϕ ′′ ≥0on[−R 2, R2], and every smooth Riemannian metricgonM, every
non-synchronized critical pointx ⋆ = (x⋆
1, . . . , x⋆
n)∈M n ofE ϕ satisfies
NX
α=1
Hessg Eϕ(x⋆)

vα,v α

≥
X
{i,j}∈E
wij ϕ′
⟨x⋆
i , x⋆
j ⟩

TM (x⋆
i , x⋆
j )>0,(3)
wherev α := (vx⋆
1 (Hα), . . . , vx⋆n(Hα))∈T x⋆Mn. Henceµ c(M) = 0:E ϕ has no spurious
second-order local maximizers.
(ii)Almost-global gradient convergence (real-analyticϕ):If, in addition,M,g, and
ϕare real-analytic (which includes linear Kuramoto–Lohe couplingϕ(t) =tand Gibbs–
Boltzmann attention kernelsϕ(t) =e βt), then for Lebesgue-almost every initial condition
x(0)∈M n, the Riemannian gradient ascent flow˙x=∇ gEϕ(x)converges to a single point
in the synchronized consensus submanifold∆ ={x 1 =···=x n}.
Proof.For (i), apply Lemma 2.1 to the product curve Γ α(t) = (γx⋆
1,Hα(t), . . . , γx⋆n,Hα(t))⊂M n
at the critical pointx ⋆ ofE ϕ. Denotingc ij(t) :=⟨γ x⋆
i ,Hα(t), γx⋆
j ,Hα(t)⟩, the chain rule gives
d2
dt2


t=0
ϕ(cij(t)) =ϕ ′′(cij(0)) (c′
ij(0))2 +ϕ ′(cij(0))c ′′
ij(0)≥ϕ ′(cij(0))c ′′
ij(0),
becauseϕ ′′ ≥0. Summing over{i, j} ∈Ewith weightsw ij >0 and overα= 1, . . . , Nyields (3).
Since Γ is connected andx⋆ /∈∆, there exists at least one edge{i, j} ∈Ewithx⋆
i ̸=x ⋆
j , for which
wijϕ′(⟨x⋆
i , x⋆
j ⟩)TM (x⋆
i , x⋆
j )>0. All other edge terms are≥0 (and vanish whenx ⋆
i =x ⋆
j because
γx,H(t) is identical at both endpoints, so⟨γ x,H(t), γx,H(t)⟩ ≡R2 has zero second derivative).
Hence at least onev α satisfies Hessg Eϕ(x⋆)[vα,v α]>0, proving thatx ⋆ is a strict saddle.
5

For (ii), sinceM n is compact and real-analytic andE ϕ is real-analytic, the  Lojasiewicz
gradient inequality [11, 1] ensures that every trajectoryx(t) of ˙x=∇ gEϕ(x) has finite length
and converges to a single critical pointx ∞ ∈Crit(E ϕ). By (i), every non-synchronized critical
point in Crit(E ϕ)\∆ is a strict saddle; by the center-stable manifold theorem and countable
Lindel¨ of covering [15, 9], the set of initial conditions converging to Crit(Eϕ)\∆ has Riemannian
measure zero.
Remark2.3 (Subtlety ofC 2 vs. Real-Analyticity).Part (i) requires onlyC 2 regularity ofϕ
and smoothness ofgbecause Lemma 2.1 is purely pointwise at critical points. In Part (ii),
real-analyticity of (M, g, ϕ) is explicitly assumed to invoke  Lojasiewicz trajectory convergence,
preventing pathologicalC ∞ limit-cycle webs of critical points where a trajectory might accu-
mulate on a continuum of strict saddles without converging to a single point.
3 Theorem 1: Universal Benignness of All Compact Coadjoint
Orbits
LetGbe any compact connected Lie group with Lie algebrag, equipped with an Ad G-invariant
inner product⟨·,·⟩ong(extending to aC-sesquilinear Hermitian inner product⟨U, V⟩ C :=
⟨U, σ(V)⟩bilin ong C =g⊗ R C, whereσis complex conjugation with respect to the compact real
formg). Fix anyX 0 ∈gand consider its adjoint (equivalently coadjoint, via⟨·,·⟩) orbit
OX0 =

Adg(X0) :g∈G
	
⊂g.
For everyX∈ OX0 , the operator ad X :g→gis skew-symmetric with respect to⟨·,·⟩. Conse-
quently, ong C, the operator
AX :=−iad X :g C →g C
is Hermitian (self-adjoint with respect to⟨·,·⟩ C), and decomposes canonically into its positive,
zero, and negative spectral eigenspaces:
gC =n +
X ⊕k X ⊕n −
X, A X =A +
X −A −
X,|ad X |=|A X|=A +
X +A −
X,(4)
whereA ±
X ⪰0 satisfyA +
XA−
X = 0,k X = ker(adX), andn ±
X = im(A±
X). Because ad X is real on
g, complex conjugation satisfiesσ(n +
X) =n −
X andσ(k X) =k X.
Definition 3.1(The K¨ ahler–Hilbert Operator ong).Let Π ±
X :g C →n ±
X denote the orthogonal
spectral projections onton ±
X. TheK¨ ahler–Hilbert operatoratX∈ OX0 is
JX :=i

Π+
X −Π −
X

.(5)
Observe three immediate properties ofJ X:
1.Reality:σ(J X(Z)) =−i(σ(Π +
XZ)−σ(Π −
XZ)) =−i(Π −
X(σZ)−Π +
X(σZ)) =J X(σZ), so
JX restricts to a real linear endomorphismJ X :g→g.
2.Skew-symmetry:Since Π ±
X are Hermitian orthogonal projections ong C,J †
X =−i(Π +
X −
Π−
X) =−J X; henceJ ⊤
X =−J X on (g,⟨·,·⟩).
3.Polar factorization:Using ad X =iA X =i(A +
X −A −
X),
adX JX =i(A +
X −A −
X)·i(Π +
X −Π −
X) =−(A +
X +A −
X) =−|ad X |,(6)
and symmetricallyJ X adX =−|ad X |, whileJ 2
X =−(Π +
X + Π−
X) acts as the canonical
Kirillov–Kostant–Souriau integrable complex structure onT XOX0 = im(adX) =g∩(n +
X ⊕
n−
X) and vanishes on ker(adX).
6

For everyH∈gandX∈ O X0 , define the smooth non-geodesic orbit curve
γX,H (t) := Ad exp(tJX(H))(X)∈ O X0 .(7)
Theorem 3.2(Universal Coadjoint Orbit Benignness — All Compact Lie Groups).LetGbe
any compact connected Lie group,X 0 ∈g, andO= Ad G(X0)⊂g. For everyX 1, X2 ∈ O, the
averaged second variation(2)of the K¨ ahler–Hilbert orbit curves(7)over any orthonormal basis
{Hα}dimg
α=1 of(g,⟨·,·⟩)satisfies the exact polar trace identity
TK¨ ahler
O (X1, X2) = 2 Tr g

adX1 adX2 +|ad X1 ||ad X2 |

= 8


(A+
1 )1/2(A−
2 )1/2

2
HS,(8)
whereA k =−iad Xk =A +
k −A −
k . Moreover,
TK¨ ahler
O (X1, X2)>0for allX 1 ̸=X 2 ∈ O.(9)
Consequently,µ c(O) = 0universally for every compact coadjoint orbit (classical or exceptional,
full or partial), every connected positively weighted graph, everyC 2 strictly increasing convex
potentialϕ, and every smooth Riemannian metricgonO; if(g, ϕ)are real-analytic, Riemannian
gradient ascent converges almost globally to consensus.
Proof. Step 1 (Exact trace identity(8)).Fork∈ {1,2}andH∈g, differentiatingγ Xk,H(t) =
Adexp(tJk(H))(Xk) att= 0 and applying (6) gives
vk(H) = [Jk(H), Xk] =−ad Xk Jk(H) =|ad Xk |(H),
ak(H) = [Jk(H), vk(H)] =

Jk(H),|ad Xk |(H)

.
By AdG-invariance of⟨·,·⟩(i.e.⟨[U, V], W⟩=−⟨V,[U, W]⟩) and skew-symmetry ofJ 1,ad X2 :
⟨a1(H), X2⟩=

[J1(H),|ad X1 |(H)], X2

=−

|ad X1 |(H),[J 1(H), X2]

=

|ad X1 |(H),ad X2 J1(H)

.
Summing over an orthonormal basis{H α}ofgand usingJ ⊤
1 =−J 1,|ad X1 |⊤ =|ad X1 |, and
J1|ad X1 |= ad X1 (sincei(Π +
1 −Π −
1 )(A+
1 +A −
1 ) =i(A +
1 −A −
1 ) = adX1 !):
X
α
⟨a1(Hα), X2⟩= Tr g

|ad X1 |ad X2 J1

= Trg

J1|ad X1 |ad X2

= Trg

adX1 adX2

.
By symmetry, P
α⟨X1, a2(Hα)⟩= Tr g(adX2 adX1 ) = Trg(adX1 adX2 ). Meanwhile,
X
α
2⟨v1(Hα), v2(Hα)⟩= 2
X
α

|ad X1 |(Hα),|ad X2 |(Hα)

= 2 Trg

|ad X1 ||ad X2 |

.
Adding the three contributions establishes the first equality of (8). Passing to the complexifi-
cationg C where adXk =i(A +
k −A −
k ) and|ad Xk |=A +
k +A −
k :
2 TrgC

adX1 adX2 +|ad X1 ||ad X2 |

= 2 TrgC

−(A+
1 −A −
1 )(A+
2 −A −
2 ) + (A+
1 +A −
1 )(A+
2 +A −
2 )

= 4 TrgC

A+
1 A−
2 +A −
1 A+
2

.
Since complex conjugationσintertwinesA +
k andA −
k (specificallyσA +
k σ=A −
k ) and pre-
serves the trace of real-symmetric products, Tr gC(A−
1 A+
2 ) = TrgC(σA+
1 A−
2 σ) = TrgC(A+
1 A−
2 ) =
TrgC(A+
1 A−
2 ), where reality follows from cyclicity andA ±
k ⪰0:
4 TrgC(A+
1 A−
2 +A −
1 A+
2 ) = 8 TrgC(A+
1 A−
2 )
= 8 TrgC

(A+
1 )1/2(A−
2 )1/2
(A+
1 )1/2(A−
2 )1/2†
= 8


(A+
1 )1/2(A−
2 )1/2

2
HS.
7

Step 2 (Strict positivity(9)for allX 1 ̸=X 2).Writeg=z(g)⊕g ss wherez(g) is the center
andg ss = [g,g] is compact semisimple. The Ad G-action fixesz(g) pointwise and ad depends
only on theg ss-projection; thus we may replaceX k by theirg ss-components and liftg∈G(with
X2 = Adg(X1)) to an element ˜gof the simply-connected compact semisimple cover eGss (whose
Lie algebra isg ss and whose adjoint action coincides with Ad g).
SupposeT K¨ ahler
O (X1, X2) = 0. By (8), (A +
1 )1/2(A−
2 )1/2 = 0, henceA +
1 A−
2 = 0, son +
1 ⊥C n−
2 .
Sinceg C =n +
2 ⊕k 2 ⊕n −
2 is an orthogonal decomposition, this means
n+
1 ⊆k 2 ⊕n +
2 =:p +
2 .
Choose a maximal torust⊂g ss∩k1 containingX 1 and a system of simple roots Π ={α1, . . . , αr}
of (gss,C,t C) such thatα j(iX1)≥0 for allj= 1, . . . , r(makingn+
1 the span of all root spacesg α
withα(iX 1)>0, andk 1 the Levi subalgebra generated bytC and Π0 :={α j ∈Π :α j(iX1) = 0}).
Letϖ 1, . . . , ϖr be the fundamental weights ofg ss,C, and define the dominant integral weight
µ:=
X
αj(iX1)>0
ϖj.
Because eGss is simply connected, the irreducible finite-dimensionalg ss,C-moduleV µ of highest
weightµintegrates to a unitary representation of eGss. Letv 1 ∈V µ \ {0}be a highest-weight
vector and setv 2 := ˜g·v1. By construction:
For everyα j ∈Π 0,⟨µ, α∨
j ⟩= 0, so bothE αj v1 = 0 andE −αj v1 = 0; hencek 1 preserves
the lineCv 1, andp +
1 =k 1 ⊕n +
1 stabilizesCv 1.
We claim that ker(n +
1 ) :={w∈V µ :Z·w= 0 for allZ∈n +
1 }=Cv 1. Indeed, since
[k1,n +
1 ]⊆n +
1 , the subspaceW:= ker(n +
1 ) isk 1-invariant. Becausek 1 is reductive,W
decomposes into irreduciblek 1-submodules. In any irreduciblek 1-summandU⊆W, pick
a nonzero vectorw 0 ∈Uannihilated byn +
k1 = L
α∈Φ+(k1) gα. Sincew 0 ∈W, it is also
annihilated byn +
1 , hence by the entire nilradicaln b1 =n +
k1 ⊕n +
1 of the Borel subalgebra
b1. By uniqueness of the highest-weight line in the irreducibleg ss,C-moduleV µ, we must
havew 0 ∈Cv 1. ThusWcontains a singlek 1-irreducible summandU∋v 1, and since
k1 ·(Cv 1)⊆Cv 1, we haveU=Cv 1, provingW=Cv 1.
Now, sincep +
2 = Ad ˜g(p+
1 ) stabilizesCv 2 andn +
1 ⊆p +
2 , everyZ∈n +
1 preservesCv 2, i.e.
Z·v 2 =χ(Z)v 2. However, everyZ∈n +
1 is ad-nilpotent (a linear combination of positive
root vectors) and hence acts nilpotently on every finite-dimensionalg ss,C-moduleV µ, forcing
χ(Z) = 0. Thereforev 2 ∈ker(n +
1 ) =Cv 1, so ˜gstabilizes the lineCv 1.
Consequently, Adg(p+
1 ) =p +
1 (sincep +
1 is precisely the Lie algebra of the stabilizer ofCv 1 in
gss,C). Becauseg∈Gcommutes with the compact real conjugationσ, we also get Ad g(p−
1 ) =p −
1 ,
and therefore Adg(k1) = Adg(p+
1 ∩p−
1 ) =k 1 and Adg(n+
1 ) =n +
1 . SinceX 1 lies in the centerz(k 1),
so doesX 2 = Adg(X1)∈z(k 1); in particular [X 1, X2] = 0, soX 1 andX 2 both lie in the same
Cartan subalgebrat⊂g ss ∩k 1. AsX 2 = Adg(X1), they are conjugate under the Weyl group
W(G, T):iX 2 =w(iX 1) for somew∈W(G, T). Finally, Ad g(n+
1 ) =n +
1 and Ad g(k1) =k 1
imply that for every rootα∈Φ +(gss,C,t C):
α(iX1)>0⇐⇒α(iX 2)>0, α(iX 1) = 0⇐⇒α(iX 2) = 0,
so bothiX 1 andiX 2 =w(iX 1) lie in the closed dominant Weyl chamber C+ ={H∈it:
αj(H)≥0∀j}. Since every Weyl group orbit intersects C+ in a unique point,iX 2 =iX 1, i.e.
X2 =X 1. Applying Lemma 2.2 concludes the proof.
Corollary 3.3(Universal Benignness of Mixed Quantum State Synchronization).LetO C
λ =
{Udiag(λ 1, . . . , λd)U† :U∈U(d)}be the isospectral orbit of mixed quantum density matrices
8

ofanyspectrumλ 1 ≥ ··· ≥λd ≥0( P
a λa = 1, arbitrary rank and eigenvalue degeneracies).
On every connected positively weighted graphΓ = (V, E, w), the Hilbert–Schmidt overlap energy
EHS(ρ) = P
{i,j}∈E wij tr(ρiρj), the Gibbs–Boltzmann quantum self-attention energyE β(ρ) =P
{i,j}∈E wijeβtr(ρ iρj) (β >0), and anyC 2 strictly increasing convex functionϕ(tr(ρ iρj))have
no spurious local maximizersunder any smooth Riemannian metric onO C
λ (Euclidean Hilbert–
Schmidt, Kirillov–Kostant–Souriau K¨ ahler, or normal homogeneous), and Riemannian gradient
ascent for real-analyticϕconverges almost globally to the synchronized quantum stateρ 1 =···=
ρn.
Proof.Under the isometric identificationρ7→iρ∈u(d) with⟨X, Y⟩=−tr(XY) = tr(ρ 1ρ2),
the density-matrix orbitO C
λ is an adjoint orbit ofG= U(d). Apply Theorem 3.2.
4 Theorem 2: Telescoping Masterβ-Flag Identity and Non-
K¨ ahler Quaternionic Flags
Theorem 3.2 completely resolves every compact K¨ ahler homogeneous space (coadjoint orbits),
yet it cannot even be formulated on a quaternionic flag manifold
FlH(k1, . . . , km) = Sp(d)
Sp(k1)× ··· ×Sp(km) (m≥3),
because FlH(k1, . . . , km) carries no invariant complex structure and is neither symmetric nor a
coadjoint orbit. Remarkably, we now unify all three division algebrasF∈ {R,C,H}(Dyson
indexβ= dim R F∈ {1,2,4}) in a single exact identity that yields both a three-line proof of
universal benignness for all quaternionic flag manifolds and a quantitative strict-saddle lower
bound.
LetH d(F) denote the real vector space ofd×dF-Hermitian matrices equipped with the
real inner product⟨A, B⟩ F = Re trF(AB) (where forF=H,H d(H) embeds intoH 2d(C) as
symplectic-Hermitian matrices with tr H(M) = 1
2 trC(M)). Fix an arbitrary spectrumλ 1 ≥
λ2 ≥ ··· ≥λd with consecutive gaps
∆r :=λ r −λ r+1 ≥0 (r= 1, . . . , d−1),
and letm≥2 be the number of distinct eigenvalues. The isospectral orbitO F
λ ={Udiag(λ)U † :
U∈U d(F)} ∼= FlF(k1, . . . , km) lies on the sphere∥ρ∥ 2
HS,F = Pd
a=1 λ2
a inH d(F). For any
ρ= Pd
a=1 λaPa ∈ OF
λ (whereP a =u au†
a are rank-1F-orthogonal eigenprojectors summing to
Id, with cumulative projectors Π r := Pr
a=1 Pa and complements Πr :=I d −Π r), define the
sign-matrix skew generatorforH∈ H d(F):
Asign
H (ρ) :=
dX
a,b=1
sgn(λa −λ b)P aHPb ∈u d(F),(10)
and the corresponding non-geodesic smooth orbit curveγsign
ρ,H (t) := exp(tAsign
H (ρ))ρexp(−tA sign
H (ρ))∈
OF
λ. Notice thatA sign
H (ρ) depends only on the eigenspace projectors ofρ(since sgn(λ a −λb) = 0
wheneverλ a =λ b), and forF=Cit coincides identically with the K¨ ahler–Hilbert generator
Jiρ(iH).
Theorem 4.1(Telescoping Masterβ-Flag Identity and Quaternionic Benignness).For every
F∈ {R,C,H}(β∈ {1,2,4}), every spectrumλ 1 ≥ ··· ≥λd, and every pairρ 1 = P
a λaPa,
ρ2 = P
c λcQc ∈ OF
λ with cumulative projectorsΠ r = Pr
a=1 Pa and eΠs = Ps
c=1 Qc, the averaged
9

second variation(2)of the sign-matrix curvesγ sign
ρ,H over any orthonormal basis ofH d(F)satisfies
the exact identity
Tsign
OF
λ
(ρ1, ρ2) =
d−1X
r=1
d−1X
s=1
∆r∆s
h
4βtr F

Πr eΠs

trF

Πr eΠs

+ 4(β−2)


Πr eΠsΠr


2
HS,F
i
.(11)
Consequently, forbothcomplex flags (β= 2) and non-K¨ ahler quaternionic flags (β= 4), every
summand in(11)is nonnegative, and we obtain the quantitative strict-saddle lower bound
Tsign
OF
λ
(ρ1, ρ2)≥β
d−1X
r=1
∆2
r


Πr−eΠr


4
HS,F ≥ β
(m−1)(λ 1 −λ d)2


ρ1−ρ2


4
HS,F >0∀ρ 1 ̸=ρ 2.
(12)
In particular, every quaternionic flag manifoldFl H(k1, . . . , km)(full or partial, arbitrary spec-
trum) satisfiesµ c(FlH(k1, . . . , km)) = 0universally under any smooth Riemannian metric and
anyC 2 strictly increasing convexϕ(with almost-global gradient convergence for real-analytic
ϕ).
Proof. Step 1 (Division-algebra Casimir contraction identity).Let{H α}be an orthonormal
basis of (H d(F),⟨·,·⟩ F). We first establish that for every matrixZ∈M d(F) (not necessarily
Hermitian),
X
α
HαZHα = β
2 trF(Z)I d +

1− β
2

Z†.(13)
Indeed, by Ud(F)-invariance andR-linearity, it suffices to verify (13) onZ=E 11,Z=E 12+E21,
andZ=E 12 −E 21:
ForZ=E 11 (trF(Z) = 1,Z † =E 11): on entry (1,1), onlyH=E 11 contributes 1 =
β
2 + (1− β
2 ); on entry (j, j) (j̸= 1), theβorthonormal basis elements in the (1, j) block
each contribute 1
2, summing to β
2 = β
2 trF(Z).
ForZ=E 12 +E 21 (trF(Z) = 0,Z † =Z): theβbasis elements in the (1,2) block have
(H)12 =e r/
√
2 and (H)21 = er/
√
2 (r= 0, . . . , β−1, withe0 = 1 ande 2
r =−1 forr≥1).
Hence (HZH) 12 = 1
2e2
r, which sums overr= 0, . . . , β−1 to1
2(1−(β−1)) = 1− β
2 .
ForZ=E 12 −E 21 (trF(Z) = 0,Z † =−Z): the same sum gives (HZH) 12 =− 1
2e2
r,
summing to−(1− β
2 ) = (1− β
2 )(Z†)12.
SettingZ=P bQc (soZ † =Q cPb), multiplying (13) on the left byQ ePa, and taking Re tr F
yields the exact contraction identity
X
α
Re trF(PaHαPbQcHαQe) = β
2 trF(PbQc) trF(QePa) +

1− β
2

Re trF(PaQcPbQe).(14)
Step 2 (ComputingT sign
OF
λ
(ρ1, ρ2)).Lets ab := sgn(λa−λb) andv ab :=s ab(λb−λa) =−|λ a−λb|.
Then
[Asign
H (ρ1), ρ1] =
X
a,b
vab PaHPb =−
X
a,b
|λa −λ b|P aHPb,
and the double commutator is

Asign
H (ρ1),[A sign
H (ρ1), ρ1]

=
X
a,b,k
(sakvkb −v akskb)P aHPkHPb.
10

Using (13) on P
α HαPkHα = β
2 Id + (1− β
2 )Pk (since trF(Pk) = 1 andP †
k =P k), and noting
thatP aPkPb = 0 whenevers ak ̸= 0 (which requiresa̸=k) ors kb ̸= 0 (k̸=b), the (1− β
2 )Pk
term vanishes identically! Only the β
2 Id term survives, givingP aIdPb =δ abPa:
X
α

Asign
Hα (ρ1),[A sign
Hα (ρ1), ρ1]

= β
2
X
a,k
(sakvka −v akska)Pa
=−β
X
a,k
|λa −λ k|s ak Pa =−β
X
a,k
(λa −λ k)Pa.
(Heres ka =−s ak andv ka =v ak =−|λ a−λk|, sos akvka−vakska =−2s ak|λa−λk|=−2(λ a−λk).)
Therefore, denotingB ae := trF(PaQe)≥0 (which is doubly stochastic: P
e Bae = P
a Bae = 1),
the two acceleration terms sum to
X
α

⟨a1(Hα), ρ2⟩F +⟨ρ 1, a2(Hα)⟩F

=−β
X
a,k,e
(λa −λ k)λeBae −β
X
c,k,a
(λc −λ k)λaBac
=−2β
X
a,e

dλa − P
k λk

λeBae
=−2β

d
X
a,e
λaλeBae −
P
k λk
2
.
Meanwhile, applying (14) to the velocity cross term 2 P
α⟨v1(Hα), v2(Hα)⟩F gives
2
X
a,b,c,e
|λa −λ b||λ c −λ e|
β
2 BaeBbc +

1− β
2

Re trF(PaQcPbQe)

.
Split each double sum over (a, b) and (c, e) into ordered pairsa < bandc < e. For the first (β)
bracket, note that
X
a,b,c,e
|λa −λ b||λ c −λ e|B aeBbc =
X
a<b,c<e
(λa −λ b)(λc −λ e)

2BaeBbc + 2BacBbe

.
Crucially, by double stochasticity ofB,
X
a<b,c<e
(λa −λ b)(λc −λ e)

BacBbe −B aeBbc

= 1
2
X
a,b,c,e
(λa −λ b)(λc −λ e)BacBbe
=d
X
a,c
λaλcBac −
X
k
λk
2
,
so adding−2β

d P
a,e λaλeBae −( P
k λk)2
cancels the 2βBacBbe term completely and doubles
the 2βBaeBbc term into 4βBaeBbc. For the second (2−β) bracket, expanding (λa−λb)(λc−λe) =
λaλc −λ aλe −λ bλc +λ bλe and using P
b Pb = P
e Qe =I d,
X
a,b,c,e
(λa −λ b)(λc −λ e) trF(PaQcPbQe) = trF(ρ1ρ2)−tr F(ρ1ρ2)−tr F(ρ2ρ1) + trF(ρ1ρ2) = 0.
Hence the (a < b, c < e) and (a < b, c > e) sums of Re trF(PaQcPbQe) are negatives of each
other, so
X
a,b,c,e
|λa −λ b||λ c −λ e|Re tr F(PaQcPbQe) = 4
X
a<b,c<e
(λa −λ b)(λc −λ e) Re trF(PaQcPbQe).
11

Combining both brackets gives the intermediate ordered-pair identity:
Tsign
OF
λ
(ρ1, ρ2) = 4β
X
a<b,c<e
(λa −λ b)(λc −λ e)BaeBbc
+ 4(2−β)
X
a<b,c<e
(λa −λ b)(λc −λ e) Re trF(PaQcPbQe).
(15)
Step 3 (Abel telescoping into(11)).Writeλ a −λ b = Pb−1
r=a ∆r fora < bandλ c −λ e =Pe−1
s=c ∆s forc < e. Swapping summation order:
X
a<b,c<e
(λa −λ b)(λc −λ e)BaeBbc =
d−1X
r=1
d−1X
s=1
∆r∆s
 X
a≤r, e>s
Bae
 X
b>r, c≤s
Bbc

=
d−1X
r,s=1
∆r∆s trF

Πr eΠs

trF

Πr eΠs

.
Identically, the second sum telescopes to Pd−1
r,s=1 ∆r∆s Re trF(Πr eΠsΠr eΠs). Substituting eΠs =
Id − eΠs and using trF(Πr eΠsΠr) = trF(ΠrΠr eΠs) = 0:
trF

Πr eΠsΠr eΠs

=−tr F

Πr eΠsΠr eΠs

=−tr F

(Πr eΠsΠr)(Πr eΠsΠr)†
=−


Πr eΠsΠr


2
HS,F.
Multiplying by 4(2−β) yields +4(β−2)∥Π r eΠsΠr∥2
HS,F, establishing (11).
Step 4 (Quantitative strict-saddle lower bound(12)forβ∈ {2,4}).Whenβ∈ {2,4}, every
summand in (11) is≥0 (since tr F(Πr eΠs) =∥Π r eΠs∥2
HS,F ≥0 andβ−2≥0). Retaining only
the diagonal termsr=sand observing that Π r, eΠr have equal rankr, we have
trF

Πr eΠr

=r−tr F(Πr eΠr) = trF

Πr eΠr

= 1
2


Πr − eΠr


2
HS,F,
so 4βtr F(Πr eΠr) trF(Πr eΠr) =β∥Π r − eΠr∥4
HS,F. Finally, by Abel summationρ 1 −ρ 2 =P
r:∆r>0 ∆r(Πr − eΠr) (which has exactlym−1 active terms). Applying the triangle in-
equality and Cauchy–Schwarz twice:
∥ρ1 −ρ 2∥2
HS,F ≤
 X
r:∆r>0
∆1/2
r ·∆ 1/2
r ∥Πr − eΠr∥HS,F
!2
≤
 d−1X
r=1
∆r
! X
r:∆r>0
∆r∥Πr − eΠr∥2
HS,F
!
,
 X
r:∆r>0
∆r∥Πr − eΠr∥2
HS,F
!2
≤(m−1)
X
r:∆r>0
∆2
r∥Πr − eΠr∥4
HS,F.
Since Pd−1
r=1 ∆r =λ 1 −λ d, combining these two inequalities yields (12). Applying Lemma 2.2
finishes the proof.
Remark4.2 (Sharpness of the Quantitative Bound).For complex Grassmannians Gr C(k, d)
(m= 2,β= 2,λ 1 −λ d = 1), the bound (12) givesT sign
GrC(k,d)(Π, eΠ)≥2∥Π− eΠ∥4
HS, which is
identically tight(equality holds for every pair Π, eΠ∈Gr C(k, d)).
12

5 Theorem 3: K¨ ahler–Hilbert Rigidity and Failure of Euclidean
and Brockett Flows
Why could neither the standard induced-Euclidean projected gradient flow nor Brockett’s
double-bracket flow certify benignness on multi-level mixed quantum state orbits (m≥3)?
We now prove that the K¨ ahler–Hilbert sign operator isuniquely forcedamong all equivariant
skew-weight flows.
Fix a nondegenerate spectrumλ 1 > λ2 >···> λ d onO C
λ (or more generally,m≥3 distinct
eigenspaces) and letW= (w ab)1≤a,b≤d be an arbitrary real skew-symmetric weight matrix
(wba =−w ab,w aa = 0). Define the equivariant skew-Hermitian generator
A(w)
H (ρ) :=
dX
a,b=1
wab PaHPb ∈u(d),
and its associated averaged second variationT (w)
OC
λ
(ρ1, ρ2) along the orbit curvesγ (w)
ρ,H(t) =
exp(tA(w)
H (ρ))ρexp(−tA (w)
H (ρ)). The three canonical flows correspond to:
1.Induced-Euclidean projected gradient:w Eucl
ab = (λ b −λ a)−1 (so [A Eucl
H (ρ), ρ] =P
a̸=b PaHPb = ProjTρOC
λ
(H) is the exact Euclidean tangential projection ofH).
2.Brockett double-bracket flow:w Brock
ab =λ b −λ a (soA Brock
H (ρ) = [H, ρ] and
[ABrock
H (ρ), ρ] =−[ρ,[ρ, H]]).
3.K¨ ahler–Hilbert / sign flow:w sign
ab = sgn(λa −λ b).
Theorem 5.1(K¨ ahler–Hilbert Rigidity and Universal Failure of Euclidean / Brockett Flows).
Letλ 1 > λ2 >···> λ d (d≥3) and letW= (w ab)be any real skew-symmetric weight matrix.
Settingv ab :=w ab(λb −λ a)andc (w)
a := Pd
k=1 w2
ak(λa −λ k):
(i)Exact master weight trace:For allρ 1, ρ2 ∈ OC
λ with overlap matrixB ae = tr(PaQe),
T(w)
OC
λ
(ρ1, ρ2) = 2
dX
a,b,c,e=1
vab vce Bae Bbc −2
dX
a,b=1

c(w)
a λb +λ ac(w)
b

Bab.(16)
In particular, for the induced-Euclidean gradient floww Eucl
ab = (λ b −λ a)−1,c (Eucl)
a =
sa(λ) := P
k̸=a(λa −λ k)−1 is precisely thefinite-free Calogero–Moser score vector, and
TEucl
OC
λ
(ρ1, ρ2) = 2
dX
a,b=1
B2
ab + 2d(d−2)−2
dX
a,b=1

sa(λ)λb +λ asb(λ)

Bab.(17)
(ii)First-order rigidity along adjacent rotations:For any adjacent pair(a, a+ 1)(1≤
a≤d−1), letρ 2(t) =U a,a+1(θ)ρ 1 Ua,a+1(θ)† be the one-parameter rotation in the(a, a+1)
eigenplane witht= sin 2 θ∈[0,1]. Then
d
dt


t=0
T(w)
OC
λ

ρ1, ρ2(t)

=−4
X
k/∈{a,a+1}
(λa −λ k)(λa+1 −λ k)

wak −w a+1,k
2 ≤0.(18)
Consequently,T (w)
OC
λ
(ρ1, ρ2)≥0for allρ 1, ρ2 ∈ OC
λ if and only ifw ab =csgn(λ a −λ b)for
some real constantc∈R(with strict positivity for allρ 1 ̸=ρ 2 iffc̸= 0).
13

(iii)Universal failure of Euclidean and Brockett flows:For every nondegenerate3-level
qutritλ= (∆ 1 + ∆2,∆ 2,0)(∆ 1,∆ 2 >0) along the(1,2)-rotation witht= sin 2 θ∈(0,1),
TEucl
OC
λ
(t) = 4t
∆2(∆1 + ∆2)

2∆2(∆1 + ∆2)t−∆ 2
1

<0∀t∈

0,min(1, t⋆
Eucl)

,(19)
TBrock
OC
λ
(t) = 4∆2
1 t

2∆2
1 t−∆ 2(∆1 + ∆2)

<0∀t∈

0,min(1, t⋆
Brock)

,(20)
Tsign
OC
λ
(t) = 8∆2
1 t2 >0∀t∈(0,1],(21)
where the critical thresholdst ⋆
Eucl = ∆2
1
2∆2(∆1+∆2) andt ⋆
Brock = ∆2(∆1+∆2)
2∆2
1
obey the exact
universal reciprocal lawt ⋆
Eucl ·t ⋆
Brock = 1
4.
Proof. Part (i).Repeating Step 2 of Theorem 4.1 forβ= 2 (where the (1− β
2 ) term vanishes
identically!), we have [A(w)
H (ρ1), ρ1] = P
a,b vabPaHPb, so the cross term is 2P
a,b,c,e vabvceBaeBbc.
For the acceleration term, P
α HαPkHα =I d gives
X
α

A(w)
Hα (ρ1),[A (w)
Hα (ρ1), ρ1]

=
X
a,k
(wakvka −v akwka)Pa = 2
X
a,k
wakvkaPa =−2
X
a
c(w)
a Pa,
sincev ka =w ka(λa −λ k) =−w ak(λa −λ k), sow akvka =−w 2
ak(λa −λ k). Contracting withρ 2
and adding the symmetric term gives (16). Forw Eucl
ab = (λb −λ a)−1,v ab = 1−δ ab, so
2
X
a,b,c,e
(1−δ ab)(1−δ ce)BaeBbc = 2

d2 −2d+
X
a,b
B2
ab

= 2
X
a,b
B2
ab + 2d(d−2)
(using P
a,b,c,e BaeBbc =d 2, P
a,c,e BaeBac = P
a 1 =d, and P
a,c B2
ac = PB2), whilec (Eucl)
a =P
k̸=a(λa −λ k)−1 =s a(λ), establishing (17).
Part (ii).For the rotation in the (p, q) eigenplane (p < q), the overlap matrix isB pp =
Bqq = 1−t,B pq =B qp =t,B kk = 1 (k /∈ {p, q}), and all other entries 0. Differentiating (16)
with respect totatt= 0:
From the cross term 2 P
a,b,c,e vabvceBaeBbc:
–Contributions with{a, b}={p, q}: (p, q, q, p) and (q, p, p, q) give 2v2
pq(1−t) 2, while
(p, q, p, q) and (q, p, q, p) give 2v2
pqt2; multiplying by the outer factor 2 gives 4v 2
pq(1−
2t+ 2t 2), whose derivative att= 0 is−8v 2
pq.
–Contributions coupling{p, q}withk /∈ {p, q}: for eachk /∈ {p, q}, the terms (p, k, k, p)
and (q, k, k, q) give (v2
pk +v 2
qk)(1−t), while (p, k, k, q) and (q, k, k, p) give 2vpkvqkt;
accounting for the transpose orientation (k, p, . . .) and the outer factor 2 yields the
O(t) derivative 4 P
k/∈{p,q}(2vpkvqk −v 2
pk −v 2
qk).
From the diagonal term−2 P
a,b(caλb +λ acb)Bab: theO(t) derivative is
4(cp −cq)(λp −λq) = 4(λp −λq)

2w2
pq(λp −λ q) +
X
k/∈{p,q}

w2
pk(λp −λ k)−w 2
qk(λq −λ k)


.
Notice that thew 2
pq term +8w2
pq(λp−λq)2 = +8v2
pq cancels−8v 2
pq identically! For eachk /∈ {p, q},
combining the remaining terms usingv pk =w pk(λk −λ p) andv qk =w qk(λk −λ q) yields:
8wpkwqk(λp −λ k)(λq −λ k)−4w 2
pk(λp −λ k)2 −4w 2
qk(λq −λ k)2
+ 4(λp −λ q)

w2
pk(λp −λ k)−w 2
qk(λq −λ k)

= 8wpkwqk(λp −λ k)(λq −λ k)−4w 2
pk(λp −λ k)(λq −λ k)−4w 2
qk(λq −λ k)(λp −λ k)
=−4(λ p −λ k)(λq −λ k) (wpk −w qk)2,
14

0 0.1 0.2 0.3 0.4 0.5 0.6 0.7 0.8 0.9 1
−2
0
2
4
min− 1
8 att= 1
8
min−2 att= 1
2
Failure region (T <0)
t= sin 2 θ∈[0,1] (one-parameter (1,2)-plane rotation)
Averaged Hessian traceT (w)
OC
λ
(t) K¨ ahler–Hilbert / Sign:Tsign(t) = 8t2 >0 (∀t >0)
Induced-Euclidean (Calogero–Moser):T Eucl(t) = 2t(4t−1)
Brockett double-bracket:T Brock(t) = 8t(t−1)<0 (∀t∈(0,1))
Figure 1: Exact comparison of the three canonical adjoint test flows on the equidistant mixed
qutrit orbitO C
(2,1,0)
∼= U(3)/T3 along a (1,2)-plane rotationt= sin 2 θ∈[0,1] (Theorem 5.1).
Both the induced-Euclidean projected gradient flow (governed by the finite-free Calogero–Moser
score vector) and Brockett’s double-bracket flow dip strictly below zero neart= 0, whereas the
uniquely rigid K¨ ahler–Hilbert sign flow remains strictly positive everywhere.
where we used−(λ p −λ k)2 + (λp −λ q)(λp −λ k) =−(λ p −λ k)(λq −λ k) and symmetrically
−(λq −λ k)2 −(λ p −λ q)(λq −λ k) =−(λ q −λ k)(λp −λ k)!
When (p, q) = (a, a+ 1) are adjacent, no eigenvalue lies strictly betweenλ a andλ a+1, so
(λa −λ k)(λa+1 −λ k)>0 foreveryk /∈ {a, a+ 1}. Hence (18) is≤0. SinceT (w)(ρ1, ρ1) = 0,
global nonnegativityT (w) ≥0 forces the derivative (18) to vanish for everya∈ {1, . . . , d−1},
hencew ak =w a+1,k for allk /∈ {a, a+ 1}. By induction:
For anyi < j < k, steppingi→i+ 1→ ··· →jshowsw ik =w jk;
By skew-symmetry, for anyi < j < k,w ij =−w ji =−w ki =w ik.
Thus all upper-triangular entriesw ab (a < b) equal a single constantc∈R, i.e.w ab =csgn(λ a −
λb)! Conversely, ifw ab =csgn(λ a −λ b), thenT (w) =c 2Tsign ≥0 by Theorem 4.1.
Part (iii).Direct substitution ofw Eucl,w Brock, andw sign into (16) ford= 3 andλ= (∆ 1 +
∆2,∆ 2,0) yields (19)–(21) immediately (independently verified in both Lean 4 and SymPy).
6 Theorem 4: Universal Real Flag-Manifold Obstruction (µ c ≥
3/5)
Having establishedµ c = 0 universally for all complex and quaternionic flag manifolds (β∈
{2,4}), we now show that the real case (β= 1) exhibits a universal, spectrum-independent
obstruction.
Theorem 6.1(Universal Real Flag-Manifold Obstruction).Letλ 1 ≥λ 2 ≥ ··· ≥λd beany
non-constant real spectrum (soλ 1 > λd, with arbitrary eigenvalue multiplicitiesk 1, . . . , km,
m≥2), and letO R
λ ={Udiag(λ)U ⊤ :U∈O(d)} ∼= FlR(k1, . . . , km). Then for every integer
mcl ≥1, the5-cycle clique blow-upC 5[Kmcl ](which hasn= 5m cl vertices and minimum degree
δ= 3m cl −1) admits a non-synchronized critical pointρ ⋆ ∈(O R
λ )n of the linear synchronization
energyE(ρ) = P
{i,j}∈E tr(ρiρj)whose Riemannian Hessian satisfies:
HessE(ρ ⋆)⪯0,ker HessE(ρ ⋆) =T ρ⋆

SO(d)·ρ ⋆
.(22)
15

Henceρ ⋆ is a spurious second-order local maximizer that is nondegenerate modulo the global
SO(d)symmetry, and consequently
µc

FlR(k1, . . . , km)

≥lim
mcl→∞
3mcl −1
5mcl
= 3
5.(23)
Proof.Letλ (1) > λ(2) be the twolargest distincteigenvalues in the spectrumλ(so every
remaining eigenvalue satisfies eitherλ c =λ (1) orλ c ≤λ (2); no eigenvalue lies strictly between
λ(1) andλ (2)!). Permuting coordinates, we may assumeλ 1 =λ (1),λ 2 =λ (2), and setD:=
λ1 −λ 2 >0.
Step 1 (Construction onC 5 and criticality).On the 5-cycleC 5 with verticesk∈ {0,1,2,3,4}
(modulo 5), defineU k ∈SO(d) to be the planar rotation by angleθ k = kπ
5 in the (1,2) coor-
dinate plane fixinge 3, . . . , ed, and setρ ⋆
k :=U kLU⊤
k whereL= diag(λ 1, . . . , λd). Observe that
U⊤
k Uk+1 =R(π/5) fork= 0,1,2,3, whileU ⊤
4 U0 =−R(π/5) on span{e 1, e2}and +I d−2 on
span{e3, . . . , ed}; since conjugation by diag(−1,−1,1, . . . ,1) fixesL, the local neighbor field
Hloc
k :=U ⊤
k (ρ⋆
k−1 +ρ ⋆
k+1)Uk is identical at every vertexkand purely diagonal:
Hloc
k = diag(h 1, h2,2λ 3, . . . ,2λd),
(
h1 = 2

λ1 cos2 π
5 +λ 2 sin2 π
5

,
h2 = 2

λ1 sin2 π
5 +λ 2 cos2 π
5

. (24)
SinceH loc
k commutes withL, we have [ρ ⋆
k, ρ⋆
k−1 +ρ ⋆
k+1] = 0 at everyk, soρ ⋆ is a critical point
ofE C5 .
Step 2 (Exact block-diagonal decomposition ofHessE C5 (ρ⋆)inQ(
√
5)).Parameterize tan-
gent variations at vertexkbyU k(t) =U k exp(tXk) withX k ∈so(d) supported on pairs
(a, b) withλ a ̸=λ b, expanded in the orthonormal basisE ab = 1√
2(eae⊤
b −e be⊤
a ) (a < b,
λa ̸=λ b). BecauseH loc
k is diagonal andU ⊤
k Uk+1 acts nontrivially only on span{e 1, e2}, the
Hessian HessE C5 (ρ⋆) decouples orthogonally into three independent families of blocks:
1.The(1,2)planar block:Restricting toX k =x kE12, the relative rotationR(π/5)
commutes withE 12 and preserves [E12, L] =−D√
2(e1e⊤
2 +e 2e⊤
1 ) up to cos 2π
5 ! Explicitly,
tr

[E12,[E 12, L]]Hloc
k

=−D(h 1 −h 2) =−2D 2 cos 2π
5 ,
tr

[E12, L]R(π
5 )[E12, L]R(π
5 )⊤
=D 2 cos 2π
5 .
In periodic Fourier modesr∈ {0,1,2,3,4}, the eigenvalues are 2D 2 cos(2π
5 )

cos(2πr
5 )−1

:
strictly negative forr∈ {1,2,3,4}(since cos 2π
5 =
√
5−1
4 >0) and 0 only forr= 0, which
corresponds to the global SO(2) rotation in the (1,2) plane.
2.The uncoupled(c, c ′)blocks (3≤c < c ′ ≤d,λ c ̸=λ c′):Both axese c, ec′ are constant
across all 5 vertices, so the (c, c′) block is simply−(λ c −λ c′)2LC5 ⪯0 (whereL C5 is the
graph Laplacian ofC 5), strictly negative except for the constant moder= 0, which is the
global SO(d) rotation in the (c, c′) plane.
3.The coupled(1, c)–(2, c)blocks (c≥3):BecauseU ⊤
4 U0 =−R(π/5) on span{e 1, e2}
while fixinge c, each indexc≥3 carries anantiperiodic5-cycle coupling (x k+5 =−x k),
diagonalized by the five antiperiodic Fourier frequenciesϕ∈ {± π
5 ,± 3π
5 , π}. Leta:=
λ1 −λ c andb:=λ 2 −λ c.
Case 3a (λ c < λ2, sog:=λ 2 −λ c >0,a=g+D > b=g >0):BothE 1c andE 2c
are tangent. Writingc 1 = cos π
5 =
√
5+1
4 ,c 2
1 = 3+
√
5
8 ,s 2
1 = 5−
√
5
8 , the 2×2 Hermitian
Fourier symbolH(ϕ) is
H(ϕ) =
−2a(ac2
1 +bs 2
1) + 2a2c1 cosϕ−2iabs 1 sinϕ
+2iabs1 sinϕ−2b(as 2
1 +bc 2
1) + 2b2c1 cosϕ

.
16

Exact evaluation inQ(
√
5) (formally certified in both Lean 4 and SymPy) gives:
ϕ=± π
5 : trH=− 5−
√
5
2 g(D+g)<0,detH= 0,
ϕ=± 3π
5 : trH=− (5 +
√
5)D2 + 20Dg+ 20g 2
4 <0,
detH= 5
4 g(D+g)(D+ 2g) 2 >0,
ϕ=π: trH=− (5 + 3
√
5)D2 + (20 + 4
√
5)(Dg+g 2)
4 <0,
detH= 5
8 g(D+g)

(1 +
√
5)D2 + (12 + 4
√
5)(Dg+g 2)

>0.
ThusH(± 3π
5 )≺0 andH(π)≺0 are strictly negative definite, whileH(± π
5 ) each
have one strictly negative eigenvalue and one zero eigenvalue—spanning precisely the
two-dimensional global SO(d) infinitesimal rotations in the (1, c) and (2, c) planes
(which rotate as (cos kπ
5 ,−sin kπ
5 ) and (sin kπ
5 ,cos kπ
5 ) in the moving frameU k, i.e.
exact frequencyϕ=± π
5 !).
Case 3b (λ c =λ 2, sog= 0,a=D,b= 0):HereE 2c is in the isotropy subalgebra
(not tangent), leaving the scalar 1×1 antiperiodic symbolH11(ϕ) = 2D2c1(cosϕ−c 1),
which equals 0 atϕ=± π
5 (the two global SO(d) rotations in (1, c) and (2, c)!),
−5+
√
5
4 D2 <0 atϕ=± 3π
5 , and− 5+3
√
5
4 D2 <0 atϕ=π.
Case 3c (λ c =λ 1, multiplicityk 1 ≥2, soa= 0,b=−D):Symmetrically,E 1c is
in the isotropy subalgebra, leaving the scalar symbolH 22(ϕ) = 2D 2c1(cosϕ−c 1),
which again vanishes only atϕ=± π
5 (the two global SO(d) rotations!) and is strictly
negative atϕ=± 3π
5 , π.
Hence HessE C5 (ρ⋆)⪯0 and its kernel has dimension equal to dim(SO(d)·ρ ⋆), establishing (22)
form cl = 1.
Step 3 (Blow-up toC 5[Kmcl ]for arbitrarym cl ≥1).Assignρ ⋆
k,s :=ρ ⋆
k to every vertex
s∈ {1, . . . , mcl}of thek-th cliqueB k inC 5[Kmcl ]. Decompose tangent variations orthogonally
into:
Clique-constant modes(X k,s = ¯Xk): the restricted energy ism 2
clEC5 (¯ρ) + const, whose
Hessian ism 2
cl HessE C5 (ρ⋆)⪯0 with kernel preciselyT ρ⋆(SO(d)·ρ ⋆).
Intra-clique zero-sum modes( Pmcl
s=1 Xk,s = 0 for eachk): all inter-clique cross terms vanish
identically, while the intra-clique coupling contributes−m cl
P
k,s ∥[Xk,s, L]∥2
F <0 and
the inter-clique local-field acceleration contributesm cl
P
k,s tr([Xk,s,[X k,s, L]]Hloc
k ). On
every tangent basis elementE ab, the diagonal coefficient tr([E ab,[E ab, L]]Hloc
k ) is strictly
negative:−2D 2 cos 2π
5 <0 on (1,2);−2(λ c −λ c′)2 <0 on (c, c′);−2(D+g)((D+g)c 2
1 +
gs2
1)<0 on (1, c);−2g((D+g)s 2
1 +gc 2
1)<0 on (2, c) (λc < λ2); and−2D 2c2
1 <0 on (2, c)
(λc =λ 1).
Therefore HessE C5[Kmcl ](ρ⋆) is strictly negative definite on every direction transverse to the
global SO(d) orbit for allm cl ≥1, proving (22)–(23).
7 Four-Layer Formal and Exact Verification Architecture
To ensure complete mathematical reproducibility with zero reliance on floating-point approxi-
mations for any proved claim, we organize verification into four strictly separated layers in the
companion repositoryhttps://github.com/lluiseriksson/coadjoint-flag-manifold-syn
chronization:
17

Universally Benign (µ c = 0)
All Compact Coadjoint Or-
bitsO X =G/C G(X)
ClassicalA n, Bn, Cn, Dn & Ex-
ceptionalG 2, F4, E6, E7, E8
TK¨ ahler= 8∥(A+
1 )1/2(A−
2 )1/2∥2
HS >0 (Thm. 3.2)
All Mixed Quantum States
OC
λ ∼= FlC(k1, . . . , km)
Arbitrary spectrumλ 1 ≥ ··· ≥λd; HS &e βtr(ρ iρj)
Unique K¨ ahler–Hilbert rigidity (Thm. 5.1)
All Quaternionic FlagsFlH(k1, . . . , km) (β= 4)
Non-K¨ ahler, non-coadjoint, non-symmetric!
Tsign ≥ 4
(m−1)(λ1−λd)2 ∥ρ1 −ρ 2∥4
HS,H (Thm. 4.1)
Universally Obstructed (µ c ≥3/5)
All Real Flag Manifolds
FlR(k1, . . . , km) (β= 1)
Arbitrary non-constant spectrumλ 1 ≥ ··· ≥λd
Sign coefficient 4(β−2) =−4<0 breaks positivity
ExactC 5[Km] antiperi-
odicQ(
√
5) trap (Thm. 6.1):
ϕ=± π
5 (det = 0, SO(d))|ϕ=± 3π
5 , π(≺0)
Why Classical Test Flows Fail (m≥3):
Induced-Euclidean (Calogero–
Moser scores a(λ)) &
Brockett double-bracket both
giveT <0 neart= 0
with exact threshold productt ⋆
Eucl ·t ⋆
Brock = 1
4
Figure 2: Unified synchronization dichotomy across compact coadjoint orbits and classical flag
manifolds overF∈ {R,C,H}. Every coadjoint orbit (classical or exceptional) and every non-
K¨ ahler quaternionic flag manifold is universally strict-saddle benign (µ c = 0), whereas every
real flag manifold obeysµ c ≥3/5.
1.Layer 1 — Standalone Zero-Mathlib Lean 4.36.0 Formalization(lean/Coa
djointFlagSync.lean,lean/AuditAxioms.lean): Twenty-five algebraic, polar,
Abel-telescoping, double Cauchy–Schwarz,O(t) rigidity, universal Euclidean/Brockett
counterexample, and exactZ[
√
5] antiperiodic stability reduction theorems compiled
underlean -DwarningAsError=truewith zero Mathlib imports. The automated ax-
iom audit (data/lean_axioms_audit.txt) certifies0 sorryAx,0 Classical.choice,
0 Lean.ofReduceBool, and0 Lean.trustCompileracross all 25 theorems (strictly
constructive[propext, Quot.sound]).
2.Layer 2 — AST-Pure Zero-Float Exact SymPy Suite(scripts/verify_coadjoi
nt_flag_sync.py): Self-audited by Python’sastmodule (ZERO FLOAT AST CLEAN: zero
float literals, zerofloat(), zeronumpy/scipy/mpmath/math, zero.evalf()). Using pure
rational orthogonal bases and exact Lagrange spectral interpolation overQ(i), it verifies:
Theorem 3.2:Direct matrix-commutator agreement with 2 Tr(ad 1 ad2 +|ad 1 ||ad 2 |) =
8 Tr(A+
1 A−
2 )>0 on five exact rational instances, including the 14-dimensional ex-
ceptional Lie algebrag 2 = Der(O) constructed explicitly overQfrom the seven cyclic
Fano-plane octonionic triples [2] with an exact rational Pythagorean automorphism
g∈G 2(Q) (cosθ= 3/5,sinθ= 4/5), verifying both the 12-dimensional full flag
G2/T2 and the 10-dimensional partial flagG 2/U(2) (Table 2).
Theorem 4.1:Direct basis-sum agreement with the Telescoping Masterβ-Flag Iden-
tity and quantitative lower bound across Fl R(1,1,1) (β= 1), Fl C(1,1,1) (β= 2),
and the non-K¨ ahler quaternionic flags FlH(1,1,1) (12-dimensional) and Fl H(2,1,1)
(20-dimensional,β= 4) using exact Cayley-rational group elements.
Theorem 5.1:Full symbolic verification of (18) for arbitrary skew weights ind= 3
andd= 4, the Calogero–Moser score identity (17), and the reciprocal threshold
product 1/4.
Theorem 6.1:Full symbolicQ(
√
5) verification of all antiperiodic Fourier modes
ϕ∈ {±π
5 ,± 3π
5 , π}, theg= 0 multiplicity boundary, and all intra-clique blow-up
diagonal terms onC 5[Kmcl ].
18

Table 2: Exact zero-float rational certificates verified inscripts/verify_coadjoint_flag_
sync.py(ZERO FLOAT AST CLEAN). Every rational value matches the direct commutator/basis
sum bit-for-bit.
Theorem Exact Rational Test Instance Dim /βExact ValueTQuant. Bound
Thm. 3.2 U(3)/T3 (mixed qutrit, CayleyU∈SU(3,Q(i))) dimg= 8 13056/169>0
Thm. 3.2 SO(5)/T2 (typeB2, Cayleyg∈SO(5,Q)) dimg= 10 84>0
Thm. 3.2 Sp(2)/T2 (typeC2, Cayleyg∈Sp(2,Q(i))) dimg= 10 74784/625>0
Thm. 3.2G 2/T2 (exceptional 12-dim full flag, Fanog2) dimg= 14 24512/625>0
Thm. 3.2G 2/U(2) (exceptional 10-dim partial flag, Fanog2) dimg= 14 2112/625>0
Thm. 4.1 Fl R(1,1,1),λ= (3,1,0)β= 1 45792/2401 —
Thm. 4.1 Fl C(1,1,1),λ= (4,1,0)β= 2 72768/841 24336/841
Thm. 4.1 Fl H(1,1,1),λ= (3,1,0) (non-K¨ ahler 12-dim)β= 4 1054/9 2738/81
Thm. 4.1 Fl H(2,1,1),λ= (4,4,2,0) (non-K¨ ahler 20-dim)β= 4 1058304/2401 346112/2401
3.Layer 3 — Self-Contained Analytic Manifold Proofs:Sections 2–6 of this
manuscript.
4.Layer 4 — Segregated Exploratory Numerics(scripts/adversarial_open_p
roblems.py, seed20261203): Strictly separated from all proved claims; confirms 24/24
convergence to consensus (0 spurious traps) for gradient ascent on non-K¨ ahler FlH(1,1,1)
overC 5, and probes Open Problem 8.1 on Bures quantum fidelity (10/12 rapid convergence
to sync, 2/12 slow-approaching trajectories at energy 4.999539/5.0, zero low-energy traps).
8 Open Problems for Future Research
We conclude with three concrete open problems motivated directly by our dichotomy:
Open Problem8.1 (Bures Quantum Fidelity and Quantum Relative Entropy Synchroniza-
tion).Corollary 3.3 provesµ c(OC
λ ) = 0 for every convex increasing function of the Hilbert–
Schmidt overlap tr(ρiρj). Does the non-EuclideanBures quantum fidelityenergyE Bures(ρ) =P
{i,j}∈E wij

tr p√ρiρj
√ρi
2 also haveµ c = 0 on every mixed quantum state orbitO C
λ ? Our
exploratory probe onC 5 forλ= (0.6,0.3,0.1) found zero low-energy traps, suggesting that the
Uhlmann purification lifting to the complex Stiefel manifold St C(d, d) may yield a benignness
proof.
Open Problem8.2 (Exact Synchronization Threshold of Real Flag Manifolds).Theorem 6.1
establishesµ c(FlR(k1, . . . , km))≥3/5 universally for every non-constant real spectrumλ,
while Ling’s dense-graph synchronization bound suggestsµ c ≤3/4 (or sharper). Does
µc(FlR(k1, . . . , km)) depend on the spectrumλor the flag signature (k 1, . . . , km), or does it
equal a universal constant strictly between 3/5 and 11/16 (as occurs forS 1 via twisted states
on denser circulant graphs)?
Open Problem8.3 (Quaternionic-K¨ ahler Wolf Spaces Beyond Classical Flags).Theorem 4.1
provesµ c = 0 for all classical non-K¨ ahler quaternionic flag manifolds FlH(k1, . . . , km), while the
Cayley planeOP 2 =F 4/Spin(9) satisfiesµ c = 0 [7]. What is the synchronization threshold
of the remaining exceptional quaternionic-K¨ ahler Wolf spaces—most notably the 8-dimensional
spaceG 2/SO(4) and the 28-dimensional spaceF 4/(Sp(3)·Sp(1))—which are neither coadjoint
orbits nor classical quaternionic flag manifolds?
AI Assistance and Reproducibility Disclosure.This manuscript, its Lean 4 formaliza-
tion, and its exact symbolic verification suite were developed by Lluis Eriksson using Google
19

Antigravity as an interactive mathematical discovery, proof-auditing, and formalization assis-
tant. All theorems are independently machine-checked via Lean 4.36.0 and the self-audited
zero-float SymPy verification certificate with digest
master sha256: f58c1822660d172ca7541cdf8b5e31d00962bb1ba10e5f0b441d3d44902f2fad
References
[1] P.-A. Absil, R. Mahony, and B. Andrews,Convergence of the iterates of descent methods
for analytic cost functions, SIAM J. Optim.16(2005), no. 2, 531–547.
[2] J. C. Baez,The octonions, Bull. Amer. Math. Soc.39(2002), no. 2, 145–205.
[3] R. W. Brockett,Dynamical systems that sort lists, diagonalize matrices, and solve linear
programming problems, Linear Algebra Appl.146(1991), 79–91.
[4] L. Eriksson,The Jordan–Dyson synchronization dichotomy, AIRR Preprint ARR-2026-
6YSRCP21FJ9MQ8WP (2026).
[5] L. Eriksson,The canonical Stiefel–Lie synchronization dichotomy, AIRR Preprint ARR-
2026-6RV8JCRV0X9GNAQ9 (2026).
[6] L. Eriksson,Unitary and multiplicative finite free information theory, AIRR Preprint ARR-
2026-58BTC6TXED819AXF (2026).
[7] L. Eriksson,The Cartan symmetric space synchronization dichotomy: Universal Hermitian
benignness, masterβ-Grassmannian identities, and simply-connected central obstructions,
AIRR Preprint ARR-2026-3X1X7GYZDN96TTSF (2026).
[8] M. Kassabov, S. H. Strogatz, and A. Townsend,Sufficiently dense Kuramoto networks are
globally synchronizing, Chaos31(2021), 073135.
[9] J. D. Lee, I. Panageas, G. Piliouras, M. Simchowitz, M. I. Jordan, and B. Recht,First-order
methods almost always avoid strict saddle points, Math. Program.176(2019), 311–337.
[10] S. Ling, R. Xu, and A. S. Bandeira,On the landscape of synchronization networks: A
perspective from nonconvex optimization, SIAM J. Optim.29(2019), no. 3, 1879–1907.
[11] S.  Lojasiewicz,Une propri´ et´ e topologique des sous-ensembles analytiques r´ eels, inLes
´Equations aux D´ eriv´ ees Partielles,´Editions du CNRS, Paris (1963), 87–89.
[12] A. W. Marcus,Polynomial convolutions and (finite) free probability, Preprint (2021).
[13] J. Markdahl,Synchronization on Riemannian manifolds: Multiply connected implies mul-
tistable, IEEE Trans. Automat. Control66(2021), no. 9, 4311–4318.
[14] J. Markdahl, J. Thunberg, and J. Gon¸ calves,Almost global consensus on then-sphere,
IEEE Trans. Automat. Control63(2018), no. 6, 1664–1675.
[15] I. Panageas and G. Piliouras,Gradient descent only converges to minimizers: Non-isolated
critical points and invariant regions, inITCS 2017, LIPIcs67(2017), 2:1–2:12.
[16] R. Taylor,There is no non-zero stable fixed point for dense networks in the homogeneous
Kuramoto model, J. Phys. A45(2012), 055102.
[17] A. Townsend, M. Stillman, and S. H. Strogatz,Dense networks that do not synchronize
and sparse ones that do, Chaos30(2020), 083142.
20

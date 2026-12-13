# The Cartan Symmetric Space Synchronization Dichotomy: Universal Hermitian Benignness, Master beta-Grassmannian Identities, and Simply-Connected Central Obstructions

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-3X1X7GYZDN96TTSF/](https://airr.science/papers/ARR-2026-3X1X7GYZDN96TTSF/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-3X1X7GYZDN96TTSF/ARR-2026-3X1X7GYZDN96TTSF-v1.pdf](https://airr.science/papers/ARR-2026-3X1X7GYZDN96TTSF/ARR-2026-3X1X7GYZDN96TTSF-v1.pdf)
- **AIRR Identifier:** `ARR-2026-3X1X7GYZDN96TTSF` (`v1`) · **Date:** `2026-12-02` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics, Differential Geometry, Dynamical Systems, Mathematical Physics
- **Keywords:** Cartan symmetric spaces, Hermitian symmetric spaces, synchronization landscape, Grassmannian, Cayley plane, Albert algebra, conformal Hessian, nonconvex optimization, Kuramoto-Lohe model, Lean 4
- **AIRR-RATING-1.4 Screening:** 5.44/10 (5★, n=4 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20263x1x7gyzdn96ttsf.v1](https://n2t.net/ark:/77985/a1arr20263x1x7gyzdn96ttsf.v1)

## How to Cite

> Lluis Eriksson (2026). The Cartan Symmetric Space Synchronization Dichotomy: Universal Hermitian Benignness, Master beta-Grassmannian Identities, and Simply-Connected Central Obstructions. AIRR.SCIENCE, ARR-2026-3X1X7GYZDN96TTSF (v1). https://airr.science/papers/ARR-2026-3X1X7GYZDN96TTSF/

```bibtex
@article{arr_2026_3x1x7gyzdn96ttsf,
  author  = {Lluis Eriksson},
  title   = {{The Cartan Symmetric Space Synchronization Dichotomy: Universal Hermitian Benignness, Master beta-Grassmannian Identities, and Simply-Connected Central Obstructions}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-3X1X7GYZDN96TTSF (v1)},
  url     = {https://airr.science/papers/ARR-2026-3X1X7GYZDN96TTSF/},
}
```

## Abstract

We map the nonconvex optimization landscape of pairwise synchronization across compact Riemannian symmetric spaces M = G/K in Elie Cartan's classification, establishing when every non-synchronized critical point of E_phi(x) = (1/2) sum_{i,j} w_{ij} phi(<x_i, x_j>) on a connected weighted graph is a strict saddle (universal benignness, extremal synchronization threshold mu_c(M) = 0) versus when dense graphs admit strictly stable spurious local maxima (mu_c(M) > 0). Our main results establish three structural pillars: (1) Universal Compact Hermitian Symmetric Space (CHSS) Theorem: for every irreducible compact Hermitian symmetric space M = O_Z subset g (ad_Z^3 = -ad_Z) -- covering all four classical infinite families (Gr_C(r,d) [AIII], complex quadrics Q^{d-2} [BDI, r=2, d>=5], SO(2d)/U(d) [DIII], Sp(d)/U(d) [CI]) and both exceptional spaces (E_6/(SO(10) U(1)) [EIII] and E_7/(E_6 U(1)) [EVII]) -- the conformal-Hessian trace over any Ad(G)-orthonormal basis of g satisfies T_M(X_1, X_2) = 2 Tr_g(ad_{X_1} ad_{X_2} + ad_{X_1}^2 ad_{X_2}^2) = 8 ||Pi_1^(+) Pi_2^(-)||_HS^2 = 8 sum_{k=1}^r sin^4(theta_k/2) + 8a sum_{j<k} sin^2(theta_j/2) sin^2(theta_k/2) > 0 for all X_1 != X_2, with short-root multiplicity b cancelling identically; hence mu_c(M) = 0 universally across all connected weighted graphs and all C^2 strictly increasing convex phi. (2) Master beta-Grassmannian and Hurwitz Division Algebra Theorem (beta in {1, 2, 4, 8}): from a unified Dyson-index completeness identity on H_d(F), T_{Gr_beta(r,d)}(P,Q) = 4 beta (r - tr_F(PQ))^2 + 4(beta - 2)(tr_F(PQ) - tr_F((PQ)^2)), proving mu_c = 0 for complex Grassmannians [AIII, beta=2] and non-Hermitian quaternionic Grassmannians Gr_H(r,d) [CII, beta=4] (quaternion-Kahler for r in {1, d-1}). Extending to the 27-dimensional Albert algebra H_3(O), an exact Peirce-projection computation yields T_{OP^2}(P,Q) = 24 sin^2(theta) + 8 sin^4(theta) > 0 (beta=8), proving mu_c(OP^2 = F_4/Spin(9)) = 0. (3) Real Grassmannian Traps, Universal SU(6)/Sp(3) Benignness, and Simply-Connected Central Obstructions Beyond pi_1: for beta=1, an exact four-block Fourier diagonalization on C_5[K_m] proves mu_c(Gr_R(r,d)) >= 3/5 for all 1 <= r <= d-1; analogous single-block C_5[K_m] traps give mu_c(U(d)/O(d)) >= 3/5 and mu_c(U(2d)/Sp(d)) >= 3/5. On the simply-connected (pi_1 = 0) spaces SU(2d)/Sp(d) (Pf = +1) and SU(d)/SO(d), we prove that the 14-dimensional non-Hermitian space SU(6)/Sp(3) is universally benign (mu_c = 0) via an exact elementary symmetric polynomial positivity identity, whereas for all d >= 5 valid central-scalar circulant cycles S_k = exp(2 pi i k / d) S_0 on C_d^(s)[K_m] (s = floor(d/4)) yield Morse-Bott strict spurious local maxima proving mu_c(SU(d)/SO(d)) >= (2 floor(d/4) + 1)/d >= 3/7 and mu_c(SU(2d)/Sp(d)) >= (2 floor(d/4) + 1)/d >= 3/7 (with >= 3/5 at d=5 and >= 5/8 at d=8). Twenty-five standalone theorems are verified in Lean 4.36.0 (0 sorryAx, 0 Classical.choice, -DwarningAsError=true), paired with an AST-pure zero-float SymPy suite (master_sha256 3b13603f981a9a1a59db2c18007b714435ee65e0b2364022aed81a06d763a51c). Repository: https://github.com/lluiseriksson/cartan-symmetric-space-synchronization (v1.0.1).

## Full Text

--- Page 1 ---
The Cartan Symmetric Space Sync hronization
Dic hotom y:
Univ ersal Hermitian Benignness, Master
β-Grassmannian Iden tities,
and Simply-Connected Cen tral Obstructions
Lluis Eriksson
Indep enden t Researc her, Östersund, Sw eden
editor@airr.science
Decem b er 2, 2026
Abstract
W e map the noncon v ex optimization landscap e of pairwise sync hronization across com-
pact Riemannian symmetric spacesM=G/Kin Élie Cartan's classication, establishing
when ev ery non-sync hronized critical p oin t ofE ϕ(x) = 1
2
P
i,j wijϕ(⟨xi, xj⟩)on a connected
w eigh ted graph is a strict saddle (univ ersal b enignness, extremal sync hronization thresh-
oldµ c(M) = 0) v ersus when dense graphs admit strictly stable spurious lo cal maxima
(µ c(M)>0). Our main results establish three structural pillars:
1.Univ ersal Compact Hermitian Symmetric Space (CHSS) Theorem:F orev-
eryirreducible compact Hermitian symmetric spaceM=O Z ⊂g(ad 3
Z =−ad Z)
co v ering all four classical innite families (Gr C(r, d)[AI I I], complex quadricsQ d−2
[BDI,r= 2,d≥5],SO(2d)/U(d)[DI I I],Sp(d)/U(d)[CI])and b oth exc eptional sp ac es
(E 6/(SO(10)·U(1))[EI I I] andE 7/(E6 ·U(1))[EVI I])the conformal-Hessian trace
o v er an yAd(G)-orthonormal basis ofgob eys the exact Lie-algebraic and restricted-
ro ot iden tit y
TM (X1, X2) = 2 Trg

adX1 adX2 + ad2
X1 ad2
X2

= 8∥Π(+)
1 Π(−)
2 ∥2
HS
= 8
rX
k=1
sin4 θk
2 + 8a
X
1≤j<k≤r
sin2 θj
2 sin2 θk
2 >0
for allX 1 ̸=X 2, with the short-ro ot m ultiplicit ybcancelling iden tically . Hence
µc(M) = 0univ ersally across all connected w eigh ted graphs and allC 2 strictly in-
creasing con v exϕ.
2.Masterβ-Grassmannian & Hurwitz Division Algebra Theorem (β∈ {1,2,4,8}):
F rom a unied Dyson-index completeness iden tit y onH d(F), w e deriv e
TGrβ(r,d)(P, Q) = 4β

r−tr F(P Q)
2
+ 4(β−2)

trF(P Q)−trF

(P Q)2
,
pro vingµ c = 0for complex Grassmannians [AI I I,β= 2] and non-Hermitian quater-
nionic GrassmanniansGr H(r, d)[CI I,β= 4] (quaternion-Kähler forr∈ {1, d−1}).
Extending to the 27-dimensional Alb ert algebraH 3(O), an exact P eirce-pro jection
computation yieldsT OP2 (P, Q) = 24 sin2 θ+ 8 sin 4 θ >0(β= 8), pro ving univ ersal
b enignness for the exceptional Ca yley o ctonionic pro jectiv e planeOP 2 =F 4/Spin(9)
[FI I].
3.Real Grassmannian T raps, Univ ersalSU(6)/Sp(3)Benignness, and Simply-
Connected Cen tral Obstructions Bey ondπ 1:F orβ= 1, an exact four-blo c k
1
AIRR.SCIENCE  ·  ARR-2026-3X1X7GYZDN96TTSF v1  [Mathematics]  2 Dec 2026

--- Page 2 ---
F ourier diagonalization on clique blo w-upsC 5[Km]pro v esµ c(GrR(r, d))≥3/5for all
1≤r≤d−1; analogous single-blo c kC 5[Km]traps giv eµ c(U(d)/O(d))≥3/5and
µc(U(2d)/Sp(d))≥3/5. On thesimply-c onne cte d(π 1 = 0) spacesSU(2d)/Sp(d)(Pf =
+1) andSU(d)/SO(d), w e pro v e that the 14-dimensional non-Hermitian symmetric
spaceSU(6)/Sp(3)is univ ersally b enign (µ c = 0) via an exact elemen tary symmetric
p olynomial p ositivit y iden tit y , whereas for alld≥5, v alid cen tral-scalar circulan t cycles
Sk =e 2πik/dS0 onC (s)
d [Km](s=⌊d/4⌋) yield MorseBott strict spurious lo cal maxima
pro vingµ c(SU(d)/SO(d))≥ 2⌊d/4⌋+1
d ≥ 3
7 andµ c(SU(2d)/Sp(d))≥ 2⌊d/4⌋+1
d ≥ 3
7 (with
≥3/5atd= 5and≥5/8atd= 8).
Core algebraic reductions, dimension budgets, completeness la ws, Alb ert-algebra P eirce
iden tities,SU(6)/Sp(3)p ositivit y , Pfaan-+1mem b ership, and blo w-up sp ectral certi-
cates are v eried b y a standalone zero-Mathlib Lean 4.36.0 dev elopmen t (25 theorems, zero
sorryAx, zeroClassical.choice) and an AST-audited zero-oat SymPy suite.
Con ten ts
1 In tro duction 2
1.1 Prior Art and the Cartan Classication Question . . . . . . . . . . . . . . . . . . 2
1.2 Summary of Main Con tributions . . . . . . . . . . . . . . . . . . . . . . . . . . . 3
2 The Conformal-Hessian A v eraging Principle on Em b edded Symmetric Spaces 4
3 Univ ersal Benignness of All Compact Hermitian Symmetric Spaces 5
4 Masterβ-Grassmannian Iden tit y and the Exceptional Ca yley PlaneOP 2 7
5 Real Grassmannians and Multiply-Connected T yp es AI and AI I:µ c ≥3/510
6 Univ ersal Benignness ofSU(6)/Sp(3)and Simply-Connected Cen tral Obstruc-
tions Bey ondπ 1 13
7 Cartan Landscap e Classication, V erication Arc hitecture, and Op en Prob-
lems 15
7.1 F ormal and Sym b olic V erication Arc hitecture . . . . . . . . . . . . . . . . . . . 15
7.2 Three Op en Problems for F uture Researc h . . . . . . . . . . . . . . . . . . . . . . 17
1 In tro duction
Nonlinear sync hronization and consensus on compact Riemannian manifolds [13, 8, 9, 1] asks
whether gradien t ascen t on a pairwise alignmen t energy
Eϕ(x1, . . . , xn) = 1
2
nX
i,j=1
wij ϕ

⟨xi, xj⟩

, x i ∈M⊂ E,(1)
o v er an undirected connected w eigh ted graphG= (V, E, w)(w ij =w ji >0on edges) con v erges
from almost ev ery initialization to global sync hronizationx 1 =···=x n, or can b ecome p er-
manen tly trapp ed at spurious (non-sync hronized) lo cal maxima. HereM⊂ Eis a canonically
em b edded compact manifold of constan t norm (∥x∥=R >0for allx∈M) in a Euclidean
space(E,⟨·,·⟩), andϕis aC 2 strictly increasing con v ex in teraction (ϕ ′ >0,ϕ ′′ ≥0; the linear
KuramotoLohe case isϕ(t) =t).
T o quan tify landscap e b enignness across dense graphs, dene theextr emal synchr onization
thr esholdµ c(M)∈[0,1]as the inm um of allµ∈[0,1]suc h that ev ery un w eigh ted connected
graphGonnv ertices with minim um degreeδ(G)≥µnadmits no spurious lo cal maxima of
2

--- Page 3 ---
Eid onM n [6, 14, 11]. A manifoldMisuniversal ly b enign(µ c(M) = 0) if ev ery connected
w eigh ted graphGis free of spurious lo cal maxima; when ev ery non-sync hronized critical p oin t is
a strict saddle (p ossesses at least one strictly p ositiv e Hessian eigen v alue), cen ter-stable manifold
results for real-analytic orC 2 strict-saddle landscap es guaran tee almost-global con v ergence of
Riemannian gradien t ascen t [5, 12, 8].
1.1 Prior Art and the Cartan Classication Question
Previous landscap e classications established foundational results on spheres, Stiefel manifolds,
and classical matrix groups:
Spheres and circles:F orS 1, t wisted states onC 5 and dense circulan t graphs yield
µc(S1)∈[0.6875,0.75][14, 6, 11], whereas Markdahl, Th un b erg, and Gonçalv es [8] pro v ed
via conformal-Hessian a v eraging thatS d−1 is univ ersally strict-saddle b enign (µ c(Sd−1) =
0) for alld≥3(extended to nonlinear con v exϕin [1]).
Stiefel manifolds, Grassmannians, Lohe mo dels, andπ 1 obstructions:Non-
Ab elian KuramotoLohe consensus on unitary , orthogonal, Grassmannian, and pro jectiv e
manifolds has b een studied extensiv ely [13, 2, 9]. In particular, Markdahl [10] sho w ed that
m ultiply-connected manifolds (π 1(M)̸= 0) generically exhibit m ultistable t wisted lo ops
on cycles, while Stiefel manifoldsV r(Rd)sync hronize almost globally for sucien tly large
am bien t dimension [9].
Op en structural question:Despite this progress on spheres, Stiefel manifolds, and
matrix groups, no unied b enign-v ersus-non-b enign landscap e classication existed across
Élie Cartan's compact Riemannian symmetric spacesM=G/K[3, 7]including complex,
quaternionic, and real Grassmannians, complex quadrics, orthogonal complex structures
SO(2d)/U(d), Siegel spacesSp(d)/U(d), real and quaternionic Lagrangian-t yp e spaces
U(d)/O(d),SU(d)/SO(d),U(2d)/Sp(d),SU(2d)/Sp(d), and the exceptional symmetric
spacesE 6/(SO(10)·U(1)),E 7/(E6 ·U(1)), andOP 2 =F 4/Spin(9). In particular, it
w as unkno wn whether simply-connectedness (π 1(M) = 0) suces for univ ersal b enignness
among irreducible compact symmetric spaces.
1.2 Summary of Main Con tributions
W e establish a broad b enign-v ersus-non-b enign sync hronization landscap e classication across
all sev en classical compact T yp e I Cartan families and three exceptional symmetric spaces (with
explicit op en regimes delineated in Section 7):
1.Univ ersal Compact Hermitian Symmetric Space Theorem (Theorem 3.1):Ev-
ery irreducible compact Hermitian symmetric spaceM=O Z ⊂gall four classical innite
families (AI I I, BDI(r= 2,d≥5), DI I I, CI)and b oth exc eptional sp ac es(EI I I and EVI I)
satises an exact three-line Lie-algebraic conformal-Hessian iden tit yT M (X1, X2) = 8∥Π(+)
1 Π(−)
2 ∥2
HS =
8 Pr
k=1 sin4(θk/2) + 8aP
j<k sin2(θj/2) sin2(θk/2)>0, pro vingµ c(M) = 0univ ersally for
all connected w eigh ted graphs and allC 2 strictly increasing con v exϕ.
2.Masterβ-Grassmannian & Exceptional Ca yley Plane Theorem (Theorem 4.2):
A cross all four Hurwitz division algebrasF∈ {R,C,H,O}(β∈ {1,2,4,8}), the pro jector
Grassmannians satisfyT Grβ(r,d)(P, Q) = 4β(r−trF(P Q))2+4(β−2)(trF(P Q)−trF((P Q)2)).
This sim ultaneously pro v esµ c = 0for complex Grassmannians [AI I I,β= 2], non-
Hermitian quaternionic GrassmanniansGr H(r, d)[CI I,β= 4], and the 16-dimensional
exceptional Ca yley planeOP 2 =F 4/Spin(9)[FI I,β= 8] in the 27-dimensional Alb ert
algebraH 3(O). In con trast, the orien ted Plüc k er double co v er fGrR(r, d)undergo es a sharp
3

--- Page 4 ---
conformal sign transition b et w eenr∈ {1,2}(b enign) and3≤r≤d−3(negativ e small-
angle conformal trace, pro v ed analytically for all(r, d)in Prop osition 4.3).
3.Real Grassmannian and Multiply-Connected AI/AI I T raps (Theorems 5.1 and 5.2):
F or all1≤r≤d−1,Gr R(r, d)admits aπ/5-t wistedC 5[Km]conguration with ex-
act four-blo c k F ourier sp ectrum strictly negativ e on ev ery mo de transv erse to the global
SO(d)orbit, pro vingµ c(GrR(r, d))≥3/5. Similarly , single-blo c kC 5[Km]lo ops pro v e
µc(U(d)/O(d))≥3/5andµ c(U(2d)/Sp(d))≥3/5for alld≥1.
4.Univ ersal Benignness ofSU(6)/Sp(3)and Simply-Connected Cen tral Obstruc-
tions Bey ondπ 1 (Theorem 6.1):On the simply-connected (π 1 = 0) spacesSU(2d)/Sp(d)
(Pf(S) = +1) andSU(d)/SO(d), w e rst pro v e that the 14-dimensional non-Hermitian
symmetric spaceSU(6)/Sp(3)(d= 3) isuniversal ly strict-sadd le b enign(µ c = 0) via
an exact elemen tary-symmetric p ositivit y decomp osition ofT SU(6)/Sp(3). Con v ersely , re-
futing an y heuristic thatπ 1(M) = 0guaran tees b enignness, foral ld≥5the discrete
cen terZ d pro duces v alid Kronec k er-factored cen tral scalar trapsS k =e 2πik/dS0 on cir-
culan t blo w-upsC (s)
d [Km](s=⌊d/4⌋), pro vingµ c(SU(d)/SO(d))≥ 2⌊d/4⌋+1
d ≥ 3
7 and
µc(SU(2d)/Sp(d))≥ 2⌊d/4⌋+1
d ≥ 3
7 (e.g.≥3/5atd= 5and≥5/8atd= 8).
2 The Conformal-Hessian A v eraging Principle on Em b edded Sym-
metric Spaces
LetM⊂(E,⟨·,·⟩)b e a compact connected real-analytic Riemannian submanifold lying on a
Euclidean sphere of constan t radius (∥x∥=R >0for allx∈M), equipp ed with the induced
metric. Notice that∥x∥=Rimplies⟨x 1, x2⟩ ≤R2 with equalit y if and only ifx 1 =x 2, so
the sync hronized diagonal∆ M ={(x, . . . , x) :x∈M}is the exact global maxim um set ofE ϕ
whenev erϕ ′ >0. F or eac h am bien t v ectorH∈ E, letV H ∈X(M)denote the Riemannian
gradien t v ector eld of the linear heigh t functionx7→ ⟨x, H⟩, i.e.,V H(x) = Π TxM (H), the
orthogonal pro jection ofHon toT xM.
Denition 2.1(Conformal-Hessian T race Kernel).Fix an orthonormal basis{H α}dimE
α=1 of
(E,⟨·,·⟩). F or an y(x 1, x2)∈M×M, letx (α)
i (t)b e the Riemannian geo desic onMwith
x(α)
i (0) =x i and˙x (α)
i (0) =V Hα(xi). Thec onformal-Hessian tr ac e kernelis
TM (x1, x2) :=
dimEX
α=1
d2
dt2


t=0

x(α)
1 (t), x(α)
2 (t)

=
dimEX
α=1

⟨¨x(α)
1 (0), x2⟩+⟨x 1,¨x(α)
2 (0)⟩+ 2⟨V Hα(x1), VHα(x2)⟩

,(2)
whic h is indep enden t of the c hoice of orthonormal basis{H α}. Note that∥x (α)(t)∥2 ≡R 2 implies
TM (x, x) = 0iden tically for allx∈M.
Lemma 2.2(Strict-Saddle Criterion for Con v ex In teractions).L etM⊂ Eb e a c omp act
c onne cte d r e al-analytic submanifold with c onstant ambient norm∥x∥=R >0, and supp ose
TM (x1, x2)>0for everyx 1 ̸=x 2 inM. L etG= (V, E, w)b e any c onne cte d weighte d gr aph with
wij =w ji >0on e dges, and letϕ∈C 2(I,R)satisfyϕ ′ >0andϕ ′′ ≥0on an op en intervalIc on-
taining{⟨x, y⟩:x, y∈M}. Then every non-synchr onize d critic al p ointx= (x 1, . . . , xn)∈M n
ofE ϕ in(1)is a strict sadd le (λ max(HessE ϕ(x))>0). Conse quently,E ϕ has no spurious lo c al
maxima (µ c(M) = 0); mor e over, for anyC 2 (in p articular r e al-analytic)ϕ, R iemannian gr adient
asc ent onM n c onver ges to the synchr onize d lo cus∆ M fr om almost every initial c ongur ation.
4

--- Page 5 ---
Pr o of.A t an y critical p oin tx∈M n ofE ϕ, the curv ex (α)(t) = (x(α)
1 (t), . . . , x(α)
n (t))is a geo desic
onM n with initial v elo cit yV Hα(x) = (VHα(x1), . . . , VHα(xn)). Hence
HessE ϕ(x)

VHα(x), VHα(x)

= d2
dt2


t=0
Eϕ

x(α)(t)

= 1
2
X
i,j
wij
"
ϕ′
⟨xi, xj⟩
 d2
dt2 ⟨x(α)
i , x(α)
j ⟩+ϕ ′′
⟨xi, xj⟩
 d
dt⟨x(α)
i , x(α)
j ⟩
2#
t=0
.
Summing o v erα= 1, . . . ,dimEand usingϕ ′′ ≥0and(···) 2 ≥0yields
dimEX
α=1
HessE ϕ(x)

VHα(x), VHα(x)

≥ 1
2
X
i,j
wij ϕ′
⟨xi, xj⟩

TM (xi, xj).
SinceGis connected andx /∈∆ M , there exists an edge(i, j)∈Ewithx i ̸=x j. Ev ery summand
is nonnegativ e (sinceT M (xi, xi) = 0b y constan t am bien t norm) and the(i, j)-term is strictly
p ositiv e b ecausew ij >0,ϕ ′ >0, andT M (xi, xj)>0. Th us P
α HessE ϕ(x)[VHα(x), VHα(x)]>0,
forcing at least one strictly p ositiv e Hessian eigen v alue. SinceM n is compact (hence second-
coun table) and ev ery critical p oin t outside∆ M is a strict saddle, co v ering the non-sync hronized
critical set b y coun tably man y lo cal cen ter-stable manifolds [12, 8] sho ws that the union of their
stable manifolds has Riemannian measure zero, yielding almost-global con v ergence of gradien t
ascen t to∆ M .
3 Univ ersal Benignness of All Compact Hermitian Symmetric
Spaces
Ev ery irreducible compact Hermitian symmetric space (CHSS)M=G/K(withGcompact
simple andKthe cen tralizer of a one-dimensional cen terz(k) =RZ) admits a canonicalAd(G)-
equiv arian t isometric em b edding as the adjoin t orbit
M=O Z ={Ad g(Z) :g∈G} ⊂g,(3)
of constan t am bien t norm∥X∥=∥Z∥>0, whereZ∈z(k)is uniquely normalized (up to sign)
so thatad Z has eigen v alues{+i,0,−i}on the complexied Lie algebrag C =p + ⊕k C ⊕p −,
equiv alen tly
ad3
X =−ad X ∀X∈M.(4)
W e equipgwith an yAd(G)-in v arian t inner pro duct⟨·,·⟩(unique up to p ositiv e scalar m ultiple on
compact simpleg), under whic had X is sk ew-symmetric (ad ⊤
X =−ad X). Cartan's classication
con tainsexactly sixirreducible compact Hermitian symmetric space families [3, 4]: four classical
innite familiesAI I I (Gr C(r, d),1≤r≤d−1), BDI(r= 2) (complex quadricsQ d−2 =
SO(d)/(SO(2)×SO(d−2)), irreducible of rank2ford≥5; noteQ 1 ∼= CP1 has rank1and
Q2 ∼= S2 ×S 2 is reducible), DI I I (SO(2d)/U(d),d≥2), and CI (Sp(d)/U(d),d≥1)plus
the t w o exceptional spaces EI I I (E 6/(SO(10)·U(1)),dim R = 32) and EVI I (E 7/(E6 ·U(1)),
dimR = 54).
Theorem 3.1(Univ ersal Compact Hermitian Symmetric Space Theorem).L etM=O Z ⊂gb e
an yirr e ducible c omp act Hermitian symmetric sp ac e of r ankrwith Kor ányiW olf r estricte d-r o ot
multiplicities(a, b)(wher eais the multiplicity of the midd le r estricte d r o ots±e j ±e k andbis
the r e al multiplicity of the short r estricte d r o ots±e k). F or every p air(X 1, X2)∈M×Mwith
Harish-Chandr a p olydisk anglesθ 1, . . . , θr ∈[0, π]:
5

--- Page 6 ---
1.Exact Lie-A lgebr aic T r ac e Identity:
TM (X1, X2) = 2 Tr g

adX1 adX2 + ad2
X1 ad2
X2

= 8


Π(+)
1 Π(−)
2


2
HS,(5)
wher eΠ (+)
k ,Π (0)
k ,Π (−)
k ar e the ortho gonal Hermitian eigenpr oje ctions ofad Xk ong C for
eigenvalues{+i,0,−i}.
2.Universal Polydisk F ormula & Identic al Short-R o ot Canc el lation:
TM (X1, X2) = 8
rX
k=1
sin4 θk
2 + 8a
X
1≤j<k≤r
sin2 θj
2 sin2 θk
2 >0∀X 1 ̸=X 2.(6)
In p articular, the short-r o ot multiplicitybc anc elsiden tically.
3.Universal Benignness:Every irr e ducible c omp act Hermitian symmetric sp ac eal l four
classic al families (AIII, BDI(r= 2,d≥5), DIII, CI) and b oth exc eptional sp ac es (EIII
and EVII)satisesµ c(M) = 0for every c onne cte d weighte d gr aph and everyC 2 strictly
incr e asing c onvexϕ.
Pr o of.Step 1 (Pro jection and symmetric-space geo desics).A tX∈M, the Cartan
decomp osition isg=k X ⊕p X withk X = ker(ad X)andT XM=p X = im(ad X). By (4),
(−ad 2
X)2 = ad4
X =−ad 2
X, and−ad 2
X is symmetric with imagep X; henceV H(X) =−ad 2
X(H)
is the exact orthogonal pro jection ofH∈gon toT XM. F or an yV∈p X, setA= [X, V]∈p X
(sinceX∈k X and[k X,p X]⊂p X). BecauseM=G/K X is a Riemannian symmetric space,
X(t) = Adexp(tA)(X)is a geo desic onMwith
˙X(0) = [A, X] = [[X, V], X] =−ad2
X(V) =V, ¨X(0) = [A, V] = [[X, V], V].
Step 2 (Three-line Lie-algebraic trace iden tit y).W riteV k =−ad 2
Xk (H)fork∈
{1,2}. Usingad-in v ariance⟨[U, W], Y⟩=⟨U,[W, Y]⟩, sk ew-symmetry ofad Xk , andad X1 (V1) =
−ad 3
X1 (H) = adX1 (H)b y (4):
⟨ ¨X1(0), X2⟩=⟨[[X 1, V1], V1], X2⟩=−⟨ad X1 (V1),ad X2 (V1)⟩
=⟨ad X1 (H),ad X2 ad2
X1 (H)⟩=−⟨H,ad X1 adX2 ad2
X1 (H)⟩.
Summing o v er an orthonormal basis{H α}ofgand applying cyclicit y of trace with (4) giv es
X
α
⟨ ¨X(α)
1 (0), X2⟩=−Tr g

adX1 adX2 ad2
X1

=−Tr g

ad3
X1 adX2

= + Trg

adX1 adX2

.
By symmetry (1↔2), P
α⟨X1, ¨X(α)
2 (0)⟩= + Trg(adX1 adX2 ). Finally ,
X
α
2⟨V (α)
1 , V(α)
2 ⟩= 2
X
α
⟨−ad 2
X1 (Hα),−ad 2
X2 (Hα)⟩= 2 Trg

ad2
X1 ad2
X2

,
establishing the rst equalit y in (5).
Step 3 (Hermitian eigenpro jection factorization).Extendad Xk complex-linearly to
gC with Hermitian inner pro duct⟨u, v⟩ C =⟨¯u, v⟩. Sincead Xk =i(Π (+)
k −Π (−)
k )and−ad 2
Xk =
Π(+)
k + Π(−)
k with orthogonal pro jectionsΠ (±)
k , expanding giv es
adX1 adX2 + ad2
X1 ad2
X2 =−

Π(+)
1 −Π (−)
1

Π(+)
2 −Π (−)
2

+

Π(+)
1 + Π(−)
1

Π(+)
2 + Π(−)
2

= 2Π(+)
1 Π(−)
2 + 2Π(−)
1 Π(+)
2 .
6

--- Page 7 ---
Because complex conjugationτong C satisesτΠ (+)
k τ= Π (−)
k , w e ha v eTr gC(Π(−)
1 Π(+)
2 ) =
TrgC(Π(+)
1 Π(−)
2 ) =∥Π (+)
1 Π(−)
2 ∥2
HS. Multiplying b y2yieldsT M (X1, X2) = 8∥Π(+)
1 Π(−)
2 ∥2
HS.
Step 4 (Harish-Chandra p olydisk decomp osition and short-ro ot cancellation).By
the Harish-ChandraMo oreW olf P olydisk Theorem [4, 15], there exists a maximal set ofr=
rank(M)strongly orthogonal noncompact ro otsγ 1, . . . , γr whose ro ot triple subalgebras generate
a compact p olydisk subalgebras= Lr
k=1 su(2)k ⊂gand an elemen tg= exp
Pr
k=1 θkYk

∈
exp(s)(θ k ∈[0, π]) suc h thatX 2 = Adg(X1)(withX 1 ̸=X 2 ⇐⇒at least oneθ k ∈(0, π]).
BecauseX 1 ∈z(k 1)satisesγ k(−iX1) = 1on eac h ro ot v ectorE γk ∈p +, the orthogonal
pro jection ofX 1 on tosisX poly
1 = Pr
k=1 iJ(k)
3 whereJ (k)
3 = 1
2 Hγk has standardsl 2-eigen v alues
±1onE ±γk (hence±1/2on the fundamen tal represen tationV 1 =C 2), while the orthogonal
remainderX ⊥
1 :=X 1−Xpoly
1 comm utes withs(soAd g(X⊥
1 ) =X ⊥
1 andX 2 = Adg(Xpoly
1 )+X ⊥
1 ).
Sincead X⊥
1
is sk ew-Hermitian and comm utes withad(s C), eac h eigenspace of−iad X⊥
1
on
gC iss C-in v arian t; rening in to orthogonal irreducibles decomp osesg C in to orthogonal(s C ⊕
CX⊥
1 )-irreducible summandsV n1 ⊗ ··· ⊗Vnr on whic h−iad X⊥
1
acts as a real scalarλand
−iad Xpoly
1
= Pr
k=1 J(k)
3 has eigen v alues ranging from− 1
2
Pnk to+ 1
2
Pnk in unit steps. Since
spec(−iad X1 )⊆ {−1,0,+1}has total width at most2, ev ery irreducible summand satisesPr
k=1 nk ≤2, lea ving exactly four mo dule t yp es:
T rivial mo dules ( Pnk = 0):λ= 0,Π (+)
1 = Π(−)
2 = 0, con tribution0.
Short-r o ot spin- 1
2 mo dules (n k = 1, others0):BecauseJ (k)
3 has eigen v alues±1/2while
spec(−iad X1 )⊆ {−1,0,+1}, the scalar c harge m ust b eλ= +1/2(eigen v alues{+1,0}) or
λ=−1/2(eigen v alues{0,−1}). BecauseX ⊥
1 =X ⊥
2 comm utes withs,b oth−iad X1 and
−iad X2 share the exact same sp ectrum{+1,0}(soΠ (−)
2 = 0) or{0,−1}(soΠ (+)
1 = 0).
HenceΠ (+)
1 Π(−)
2 = 0identic al lyon ev ery short-ro ot mo dule, killing theb-m ultiplicit y
completely .
L ong-r o ot spin-1mo dules (n k = 2, others0;sl 2(C)k, multiplicity1p erk):Hereλ= 0, and
the Wigner rotatione −iθkJ(k)
2 maps|−1⟩ 7→sin 2(θk/2)|+1⟩+. . ., yieldingTr(Π (+)
1 Π(−)
2 ) =
|⟨+1|e−iθkJ2 | −1⟩|2 = sin4(θk/2).
Midd le-r o ot bi-fundamental mo dules (n j =n k = 1, others0;C 2 ⊗C 2, multiplicityap er
p airj < k):Hereλ= 0, with+1w eigh t|++⟩ ∈p +,−1w eigh t|−−⟩ ∈p −, and0w eigh ts
|+−⟩,| −+⟩ ∈kC. The n um b er of copies p er pairj < kequalsdim C(p+
ej+ek ) =a(the
middle restricted-ro ot m ultiplicit y). The rotatione −iθjs2 ⊗e −iθks2 yields|⟨+ +|e −iθjs2 ⊗
e−iθks2 | − −⟩|2 = sin2(θj/2) sin2(θk/2).
Summing all con tributions and m ultiplying b y8pro v es (6). Strict p ositivit y forX 1 ̸=X 2 follo ws
immediately sincea≥0andsin 4(θk/2)>0for an yθ k ∈(0, π]. P art 3 then follo ws directly
from Lemma 2.2.
R emark3.2 (Dual Linear-T erm Cancellation in DI I I vs. CI).In concrete matrix co ordinates, (6)
explains an exact cancellation b et w een T yp es DI I I (SO(2d)/U(d),a= 4) and CI (Sp(d)/U(d),
a= 1). W ritingt 1 =−ℜtr(J 1J2)andt 2 =ℜtr((J 1J2)2)withJ 2 =−I 2d, direct matrix
calculation yields
TDIII = 1
4 (2d−t 1)2 −(2d−t 1) + 1
4 (2d−t 2), T CI = 1
4 (2d−t 1)2 + (2d−t 1)− 1
4 (2d−t 2),
where opp osite signs in the linear terms cancel iden tically up on substituting the m ultiplicit y-4
(DI I I) v ersus m ultiplicit y-2(CI) eigen v alue structure, lea ving8 Ps4
k + 32P
j<k s2
j s2
k (DI I I) and
8 Ps4
k + 8P
j<k s2
j s2
k (CI). F or the exceptional spaces, EI I I (E 6/(SO(10)·U(1))) has(r, a, b C) =
(2,6,4)(dim C = 2 + 6 + 8 = 16,dim R = 32) and EVI I (E 7/(E6 ·U(1))) has(r, a, b C) = (3,8,0)
(dim C = 3 + 24 = 27,dim R = 54).
7

--- Page 8 ---
4 Masterβ-Grassmannian Iden tit y and the Exceptional Ca yley
PlaneOP 2
Theorem 3.1 settles all Hermitian symmetric spaces, but what ab outnon-HermitianGrassmannians
sp ecically real GrassmanniansGr R(r, d)[BDI,β= 1], quaternionic GrassmanniansGr H(r, d)
[CI I,β= 4] (quaternion-Kähler forr∈ {1, d−1}), and the exceptional Ca yley o ctonionic pro jec-
tiv e planeOP 2 =F 4/Spin(9)[FI I,β= 8]? All four Hurwitz division algebrasF∈ {R,C,H,O}
unify under a single pro jector-Jordan form ula.
Lemma 4.1(Univ ersal Dyson-Index Completeness Iden tit y).L etF∈ {R,C,H}with Dyson
indexβ= dim R F∈ {1,2,4}, and letH d(F) ={H∈M d(F) :H † =H}c arry the r e al inner
pr o duct⟨A, B⟩=ℜtr F(AB). F or any orthonormal b asis{H α}ofH d(F)and any matrixY∈
Md(F):
X
α
HαY Hα = β
2 trF(Y)I d +

1− β
2

Y †,(7)
wher etr F(Y) :=ℜtr H(Y)whenβ= 4.
Pr o of.W rite the ONB as{E aa}d
a=1 ∪
 1√
2 (uℓEab + ¯uℓEba) : 1≤a < b≤d,1≤ℓ≤β
	
, where
{uℓ}β
ℓ=1 is the standard real orthonormal basis ofF({1},{1, i}, or{1, i, j, k}). F or ev eryy∈F,
direct ev aluation on the basis units giv es
βX
ℓ=1
uℓy¯uℓ =



y(β= 1),
2y(β= 2),
4ℜ(y) (β= 4),
and
βX
ℓ=1
uℓyuℓ = (2−β)¯y(∀β∈ {1,2,4}).
No w ev aluate eac h en try of P
α HαY Hα:
Diagonal(a, a):Y aa + 1
2
P
b̸=a
Pβ
ℓ=1 uℓYbb¯uℓ. Substituting the rst a v eraging iden tit y
giv es: forβ= 1, 1
2 tr(Y) + 1
2 Yaa; forβ= 2,Y aa + P
b̸=a Ybb = tr(Y); and forβ= 4,
Yaa+2 P
b̸=a ℜ(Ybb) = 2ℜtr H(Y)+

Yaa−2ℜ(Yaa)

= 2ℜtr H(Y)− ¯Yaa, sincey−2ℜ(y) =−¯y
for ally∈H.
O-diagonal(a, b)(a̸=b):Only the(a, b)-basis elemen ts con tribute, giving 1
2
Pβ
ℓ=1 uℓYbauℓ =
2−β
2
¯Yba = (1− β
2 )(Y †)ab.
Com bining diagonal and o-diagonal en tries pro v es (7) for allβ∈ {1,2,4}.
Theorem 4.2(Masterβ-Grassmannian & Exceptional Ca yley Plane Theorem).
1.Division-A lgebr a Gr assmannians (β∈ {1,2,4}):Emb e dGr F(r, d) ={P∈ Hd(F) :
P2 =P,tr F(P) =r}(1≤r≤d−1) with inner pr o duct⟨P, Q⟩=ℜtr F(P Q)(c onstant
norm∥P∥= √r). Then for al lP, Q∈Gr F(r, d)with Jor dan princip al anglesθ 1, . . . , θm ∈
[0, π/2](m= min(r, d−r)) ands k = sinθ k:
TGrβ(r,d)(P, Q) = 4β

r−tr F(P Q)
2 + 4(β−2)

trF(P Q)−trF

(P Q)2
= 4β
 mX
k=1
s2
k
!2
+ 4(β−2)
mX
k=1
s2
k(1−s 2
k).(8)
In p articular, b othc omplex Gr assmanniansGr C(r, d)[AIII,β= 2] andnon-Hermitian
quaternionic Gr assmanniansGr H(r, d)[CII,β= 4] satisfyT β(P, Q)>0for al lP̸=Q
and ar e universal ly b enign (µ c = 0) for al lC 2 strictly incr e asing c onvexϕ.
8

--- Page 9 ---
2.Exc eptional Cayley PlaneOP 2 =F 4/Spin(9)(β= 8, Cartan T yp e FII):Emb e d
OP2 ={P∈ H3(O) :P◦P=P,tr(P) = 1}in the 27-dimensional A lb ert Jor dan algebr a
H3(O)with tr ac e inner pr o duct⟨X, Y⟩= tr(X◦Y)(c onstant norm∥P∥= 1). F or any
P, Q∈OP 2 with⟨P, Q⟩= cos 2 θ:
TOP2 (P, Q) = 32 sin4 θ+ 24 sin2 θcos 2 θ= 24 sin 2 θ+ 8 sin4 θ >0∀P̸=Q,(9)
matching(8)atr= 1, β= 8. Henc e the non-Hermitian exc eptional symmetric sp ac e
OP2 =F 4/Spin(9)is universal ly strict-sadd le b enign (µ c(OP2) = 0) for al lC 2 strictly
incr e asing c onvexϕ.
3.R e al Gr assmannian Sign Change (β= 1):OnGr R(r, d), for a single princip al angle
θ∈(0, π/4),T Gr1(r,d)(P, Q) = 4 sin2 θ(2 sin2 θ−1)<0.
Pr o of.P art 1 (F our-line pro of from Lemma 4.1).W rite ¯P=I−P, ¯Q=I−Q,t 1 =
trF(P Q),t 2 = tr F((P Q)2). The tangen t space atPis{V∈ H d(F) :P V+V P=V}, so
VP =P H¯P+ ¯P HP, and the symmetric-space geo desicP(t) =e t[VP ,P] P e−t[VP ,P] satises ¨P(0) =
2(I−2P)V 2
P . Applying (7) toV 2
P =P H¯P HP+ ¯P HP H¯P(where(1− β
2 ) ¯Pand(1− β
2 )Pv anish
under sandwic hing b yPand ¯P):
X
α
V 2
P,α = β
2 (d−r)P+ β
2 r ¯P=⇒
X
α
trF
 ¨PαQ+P ¨Qα

= 2β

r2 −dt 1

.
Next, expandtr F(VP VQ) = trF(P H¯P QH¯Q+P H ¯P ¯QHQ+ ¯P HP QH¯Q+ ¯P HP¯QHQ). Apply-
ing (7) to eac h of the four terms and noting that all fourY †-con tractions equalt 2−t1 =−(t 1−t2)
giv es
2
X
α
trF(VP,αVQ,α) = 2β

(r−t 1)2 +t 1(d−2r+t 1)

+ 4(β−2)(t 1 −t 2).
A dding the t w o displa ys cancels the dimensiondiden tically:
2β(r2 −dt 1) + 2β

(r−t 1)2 +t 1(d−2r+t 1)

= 4β(r−t 1)2,
pro ving (8). W ritingt 1 =r− Pm
k=1 s2
k andt 1 −t 2 = Pm
k=1 s2
k(1−s 2
k)yields the principal-angle
form.
P art 2 (Exact 27-dimensional Alb ert algebra P eirce pro of forOP 2 =F 4/Spin(9)).
In the Euclidean Jordan algebraH 3(O)with Jordan pro ductX◦Y= 1
2 (XY+Y X), the
tangen t space at an y primitiv e idemp oten tP∈OP 2 is the P eirce 1
2 -space{V:P◦V= 1
2 V},
with exact orthogonal pro jectionV H(P) = 4(P◦H−P◦(P◦H))(since4L P (I−L P )acts
as0,1,0on the P eirce1, 1
2 ,0spaces). Dieren tiatingP(t)◦P(t) =P(t)t wice giv es( 1
2 I−
LP ) ¨P(0) =V◦V∈ P 1 ⊕ P0, solv ed uniquely b y ¨P(0) = 2(V◦V−2P◦(V◦V)). Because
F4 = Aut(H3(O))acts transitiv ely on geo desic pairs of the rank-1symmetric spaceOP 2, w e ma y
tak eP 1 =E 11 andP 2 = (cos2 θ,sin 2 θ,0; 0,0,cosθsinθ·e 0)insideH 3(R)⊂ H3(O). Summing
⟨ ¨P1, P2⟩+⟨P 1, ¨P2⟩+ 2⟨V 1, V2⟩o v er the 27-elemen t orthonormal basis ofH 3(O)(3 diagonal + 8
in slot(1,2)+ 8 in slot(3,1)+ 8 in slot(2,3)):
E 11 andE 22 eac h con tribute2 sin 2 θcos 2 θ(2 sin2 θ−1),E 33 con tributes0, ande 0 in
slot(1,2)con tributes4 sin 4 θ(2 sin2 θ−1); these fourRP 1-slice basis v ectors sum to
4 sin2 θ(2 sin2 θ−1);
The 7 imaginary o ctonion unitse 1, . . . , e7 in slot(1,2)eac h con tribute4 sin 2 θ(total
28 sin2 θ);
Eac h of the 8 units in slot(2,3)con tributes−sin 2 θcos 2 θwhile eac h of the 8 units in slot
(3,1)con tributes+ sin 2 θcos 2 θ(0net con tribution).
9

--- Page 10 ---
0 π/8 π/4 3π/8 π/2
0
10
20
30
Principal angleθ(radians)
Conformal-Hessian traceT FPd−1 (θ)
β= 1:RP d−1 [BDI] (sign c hange on(0, π/4))
β= 2:CP d−1 [AI I I] (critical threshold,>0)
β= 4:HP d−1 [CI I] (quaternion-Kähler,>0)
β= 8:OP 2 =F 4/Spin(9)[FI I] (Ca yley plane,>0)
Figure 1: The HurwitzDysonβ-phase transition for pro jectiv e symmetric spacesFP d−1 (β∈
{1,2,4,8}):T β(θ) = 4(β−2) sin2 θ+8 sin4 θ. The complex pro jectiv e space (β= 2, pure quan tum
states) sits at the exact critical threshold where thesin 2 θterm v anishes;β= 1dips negativ e
on(0, π/4), whileβ= 2,4,8(including the exceptional Ca yley planeOP 2 =F 4/Spin(9)) are
strictly p ositiv e on all of(0, π/2].
A dding giv es4 sin 2 θ(2 sin2 θ−1)+28 sin2 θ= 24 sin 2 θ+8 sin4 θ, whic h is also v eried sym b olically
en try-b y-en try in our zero-oat SymPy suite. Strict p ositivit y follo ws for allθ∈(0, π/2], and
Lemma 2.2 yieldsµ c(OP2) = 0.
What happ ens if w e lift the non-b enign real GrassmannianGr R(r, d)(π1 =Z 2) to itssimply-
c onne cte dorien ted double co v er fGrR(r, d) = SO(d)/(SO(r)×SO(d−r))via the canonical Plüc k er
em b eddingU7→u 1 ∧ ··· ∧ur ∈S (d
r)−1 ⊂Λ rRd? F orr= 1( fGrR(1, d) =Sd−1,d≥3) and
r= 2( fGrR(2, d) =Qd−2, Theorem 3.1), the landscap e is univ ersally b enign. Surprisingly , the
conformal-Hessian metho d breaks do wn immediately atr= 3:
Prop osition 4.3(Plüc k er Conformal-Hessian Sign T ransition on fGrR(r, d)).Under the c anon-
ic al Plücker emb e dding fGrR(r, d),→S (d
r)−1 ⊂Λ rRd (1≤r≤d−1), two oriente dr-planes
diering by a single princip al angleα∈(0, π]satisfy
TfGrR(r,d)(α,0, . . . ,0) = 2(1−cosα)

(d−2)−

r(d−r)−d+ 2

cosα

.(10)
Asα→0 +, the le ading term is−2(r−2)(d−r−2)(1−cosα), which is strictly ne gative for al l
3≤r≤d−3(explicitly, for fGrR(3,6)atcosα= 24/25,T fGrR(3,6) =−40/625 =−8/125<0).
Pr o of.BySO(d)-in v ariance and complemen tarit y fGrR(r, d)∼= fGrR(d−r, d), assumer≤d−r
and setU 1 = [e1, . . . , er],U 2 = [ce1 +se r+1, e2, . . . , er](c= cosα, s= sinα), with orthonor-
mal complemen tsU ⊥
1 = [e r+1, . . . , ed]andU ⊥
2 = [−se 1 +ce r+1, er+2, . . . , ed]. The tangen t
space atU k is spanned b y ther(d−r)orthonormal blades obtained b y replacing one column
b∈ {1, . . . , r}ofUk b y one columna∈ {1, . . . , d−r}ofU ⊥
k , and along geo desicU k(t) =
Uk +tU ⊥
k Ak − t2
2 UkA⊤
k Ak +O(t 3)the o v erlapf(t) = det(U 1(t)⊤U2(t))has second deriv a-
tiv e ¨f(0) =c

tr(M−1
0 M2) + (tr(M −1
0 M1))2 −tr((M −1
0 M1)2)

whereM 0 = diag(c,1, . . . ,1),
M1 = (U⊥
1 A1)⊤U2+U⊤
1 (U⊥
2 A2), andM 2 =−(U 1A⊤
1 A1)⊤U2−U⊤
1 (U2A⊤
2 A2)+2(U⊥
1 A1)⊤(U⊥
2 A2).
W ritingR 0 ={2, . . . , r}(sizer−1) andU 0 ={r+ 2, . . . , d}(sized−r−1), a Plüc k er basis
bladee I (I∈
[d]
r

) has nonzero pro jection on toT U1
fGrR(r, d)orT U2
fGrR(r, d)if and only ifI
b elongs to one of exactly six subset classes:
10

--- Page 11 ---
1.I={1} ∪R 0 (coun t1):A 1 = 0,(A 2)1,1 =−s; con tributesc(c 2 −1).
2.I={r+ 1} ∪R 0 (coun t1):(A 1)1,1 = 1,(A 2)1,1 =c; con tributes−c(1−c) 2. T ogether
Classes 12 sum toc(c−1)(c+ 1−(c−1)) =−2c(1−c).
3.I={1, r+ 1} ∪(R 0 \ {b})(b∈R 0, coun tr−1): eac h giv es(A 1)1,b =±1,(A 2)1,b =±1,
con tributing2(1−c).
4.I=R 0 ∪ {a}(a∈U 0, coun td−r−1): eac h giv es(A 1)a,1 =±1,(A 2)a,1 =±c(withe a
xed), con tributing2(1−c). T ogether Classes 34 sum to2(d−2)(1−c).
5.I={1}∪(R 0 \{b})∪{a}(coun t(r−1)(d−r−1)): eac h has(A 1)a,b =±1,(A 2)a,b =±c,
con tributing−c(1−c) 2.
6.I={r+ 1} ∪(R 0 \ {b})∪ {a}(coun t(r−1)(d−r−1)): eac h hasA 1 = 0,(A 2)a,b =±s,
con tributingc(c 2 −1). T ogether Classes 56 sum to−2(r−1)(d−r−1)c(1−c).
Summing all six classes and using1 + (r−1)(d−r−1) =r(d−r)−d+ 2yields
TfGrR(r,d)(α,0, . . . ,0) = 2(d−2)(1−c)−2

1+(r−1)(d−r−1)

c(1−c) = 2(1−c)

(d−2)−

r(d−r)−d+2

c

,
pro ving (10) for all1≤r≤d−1. Expanding aroundc= 1giv es(d−2)−(r(d−r)−d+ 2) =
−(r−2)(d−r−2)<0for3≤r≤d−3.
5 Real Grassmannians and Multiply-Connected T yp es AI and
AI I:µ c ≥3/5
W e no w sho w that the sign c hange atβ= 1onGr R(r, d)and the non trivialπ 1 =ZonU(d)/O(d)
[AI] andU(2d)/Sp(d)[AI I] pro duce gen uine, strictly stable spurious lo cal maxima on dense clique
blo w-upsC 5[Km](where eac h v ertex ofC 5 is replaced b y a cliqueK m, givingN= 5mv ertices
and minim um degreeδ= 3m−1, henceδ/N→3/5).
Recall that if a critical p oin tx∈M n ofE id b elongs to a smo oth orbitO=G·xof
global isometries ofE id, thenT xO ⊆ker HessEid(x). IfHessE id(x)isstrictly ne gative denite
on the ortho gonal c omplement(T xO)⊥, thenOis a MorseBott nondegenerate lo cal maxim um
submanifold ofE id and a normally h yp erb olic attractor for Riemannian gradien t ascen t with an
op en (hence p ositiv e-measure) basin of attraction.
Theorem 5.1(Real GrassmannianC 5[Km]T raps:µ c(GrR(r, d))≥3/5).F or everyd≥2and
every1≤r≤d−1, letv k = (cos kπ
n ,sin kπ
n ,0, . . . ,0)⊤ ∈R d (k∈Z n,n≥5) and dene
theπ/n-twiste d lo opP k ∈Gr R(r, d)as the ortho gonal pr oje ctor ontospan(v k, e3, . . . , er+1). F or
everym≥1, the cluster-c onstant liftP k,ℓ =P k onC n[Km]is a critic al p oint ofE id(P) =
1
2
P
u∼v tr(PuPv)whose R iemannian Hessian satises:
1.Exact F our-Blo ck Inter-Cluster Sp e ctrum:On cluster-c onstant p erturb ations,HessE id =
m·H Cn, which blo ck-diagonalizes into four ortho gonal blo cks overT Pk GrR(r, d):
In-plane(1,1)(v k ↔v ⊥
k , mult.1):−cos( 2π
n )L Cn, with eigenvalues−2 cos( 2π
n )(1−
cos 2πq
n )≤0(q= 0gives1zer o mo de).
An ti-p erio dic mixed(1,2)and(2,1)(v k ↔e b ande a ↔v ⊥
k , total mult.(d−r−1) +
(r−1) =d−2): half-inte ger F ourier eigenvalues2 cos( π
n)

cos (2q+1)π
n −cos π
n

≤0
(q∈ {0, n−1}give2(d−2)zer o mo des).
Fixed complemen t(2,2)(e a ↔e b, mult.(r−1)(d−r−1)):−L Cn ⊗I(r−1)(d−r−1) ≤0
(q= 0gives(r−1)(d−r−1)zer o mo des).
11

--- Page 12 ---
2.Exact Glob alSO(d)Orbit A c c ounting:The total zer o-eigenvalue multiplicity is
1 + 2(d−2) + (r−1)(d−r−1) = d(d−1)
2 − (r−1)(r−2)
2 − (d−r−1)(d−r−2)
2
= dim

SO(d)·P

,
matching the exact dimension of the glob alSO(d)symmetry orbit (stabilizerSO(r−1)×
SO(d−r−1)).
3.Strict Intr a-Cluster Ne gativity:Every intr a-cluster mo de (ortho gonal to1 m on a clique
Km) has strictly ne gative curvatur e: forn≥5, the four blo ck eigenvalues p er cluster ar e
−m(1 + 2 cos2π
n )<0,−m(1 + 2 cos 2 π
n)<0(twic e), and−3m <0.
Conse quently, forn= 5andm→ ∞,Pis a MorseBott strict spurious lo c al maximum on
C5[Km], pr ovingµ c(GrR(r, d))≥3/5for al l1≤r≤d−1.
Pr o of.A tP k, the neigh b or sum onC n isS (1)
k =P k−1+Pk+1 = 2 cos2(π
n)v kv⊤
k +2 sin2(π
n)v ⊥
k (v⊥
k )⊤+
2 Pr+1
a=3 eae⊤
a , whic h comm utes withP k; hencegrad k Eid = [P k,[P k, S(1)
k ]] = 0onC n and on
Cn[Km](whereS k = (m−1)Pk +mS(1)
k ). Using the orthonormal tangen t basisV u,w = 1√
2 (uw⊤+
wu⊤)(u∈imP k,w∈kerP k) and ¨Pk = 2(I−2P k)V 2, notice2(I−2P k)V 2
u,w =ww ⊤ −uu ⊤, so
theC n diagonal curv aturetr((ww ⊤ −uu ⊤)S(1)
k )equals:
Blo c k(1,1)(u=v k, w=v ⊥
k ):2 sin 2(π
n)−2 cos 2(π
n) =−2 cos( 2π
n ); o-diagonal coupling
tr(VkVk±1) = cos( 2π
n ). SinceL Cn = 2I−A Cn has diagonal+2and o-diagonal−1, this
blo c k is exactly−cos( 2π
n )LCn, whic h is strictly negativ e on1 ⊥
n for alln≥5.
Blo c ks(1,2)and(2,1): diagonal curv ature−2 cos 2(π
n); o-diagonal couplingtr(V kVk±1) =
cos(π
n), with an ti-p erio dic b oundary t wistv k+n =−v k. Discrete F ourier transform at half-
in teger momen taω q = (2q+1)π
n yields2 cos( π
n)(cosω q −cos π
n)≤0, v anishing exclusiv ely at
q= 0, n−1.
Blo c k(2,2): diagonal curv ature−2, o-diagonal+1, giving−L Cn.
OnC n[Km], in ter-cluster mo des scale b ym, while on an y in tra-cluster v ectory∈1 ⊥
m within
cliquek, in ter-cluster couplings sum to zero, the o wn-cluster term(m−1)P k con tributestr((ww ⊤−
uu⊤)(m−1)P k) =−(m−1), and the clique adjacencyA Km acts as−1on1 ⊥
m (con tributing
−1). A dding giv estr((ww ⊤ −uu ⊤)Sk)−1:
λ(1,1)
intra =−(m−1)−2mcos 2π
n −1 =−m

1 + 2 cos2π
n

<0,
λ(1,2)
intra =λ (2,1)
intra =−(m−1)−2mcos 2 π
n −1 =−m

1 + 2 cos2 π
n

<0, λ (2,2)
intra =−(m−1)−2m−1 =−3m <0.
F orn= 5(cos π
5 = 1+
√
5
4 ,cos 2π
5 =
√
5−1
4 ), these ev aluate to−m 1+
√
5
2 ,−m 7+
√
5
4 , and−3m.
Since 3m−1
5m → 3
5 asm→ ∞, w e concludeµ c(GrR(r, d))≥3/5.
Theorem 5.2(Multiply-Connected T yp es AI and AI I:µ c ≥3/5).Equip T yp e AI (U(d)/O(d) =
{S∈U(d) :S ⊤ =S}) and T yp e AII (U(2d)/Sp(d) ={S∈U(2d) :S ⊤ =−S}) with the
c anonic al inner pr o duct⟨S 1, S2⟩=ℜtr(S †
1S2). F or everyd≥1, the single-blo ckC 5[Km]twiste d
cycles
SAI
k = diag

e2πik/5,1, . . . ,1

∈U(d)/O(d), S AII
k = diag

e2πik/5J2, J2, . . . , J2

∈U(2d)/Sp(d)
(wher eJ 2 =
 0 1
−1 0

) ar e MorseBott strict spurious lo c al maxima onC 5[Km], with zer o-eigenvalue
multiplicities matching the exact glob al symmetry orbit dimensions d2+3d−2
2 (stabilizerO(d−1)⊂
U(d)) and2d 2 + 3d−4(stabilizerSp(1)×Sp(d−1)⊂U(2d)). Henc eµ c(U(d)/O(d))≥3/5and
µc(U(2d)/Sp(d))≥3/5for al ld≥1.
12

--- Page 13 ---
Pr o of.W rite geo desics asS(t) =Sexp(tS †V)with ¨S(0) =V S †VforV∈T SM. OnC 5,
the tangen t basis atS AI
k decomp oses in to three decoupled blo c ks: the(1,1)phase mo de (Ku-
ramoto sp ectrum−cos( 2π
5 )LC5 ,1zero mo de), thed−1mixed(1, j)mo des (j≥2, where
Vk,j =e iπk/5(iE1j +iE j1)/
√
2has diagonal curv ature−1−cos 2π
5 =−2 cos 2 π
5 and neigh b or
couplingcos π
5 with an ti-p erio dic t wiste iπ5/5 =−1, giving the exact an ti-p erio dicC 5 sp ectrum
2 cos(π
5 )(cos (2q+1)π
5 −cos π
5 )≤0and2(d−1)zero mo des), and the d(d−1)
2 xed(j, l)mo des
(2≤j≤l≤d, sp ectrum−L C5 , d(d−1)
2 zero mo des). T otal zero mo des:1 + 2(d−1) + d(d−1)
2 =
d2+3d−2
2 = dim U(d)−dim O(d−1).
Similarly , onS AII
k , writeT SAII
k
(U(2d)/Sp(d))in2×2quaternionic blo c ks:
Blo ck(1,1)(dim1,V=e 2πik/5(iJ2)/
√
2): diagonal curv ature−2 cos 2π
5 , neigh b or coupling
cos 2π
5 , giving−cos( 2π
5 )LC5 (1zero mo de).
Mixe d blo cks(1, j)(j= 2, . . . , d)(4 real tangen t directions p er blo c k via2×2matricesM
satisfyingJ 2M†J2 =M, scaled b ye iπk/5; total dim4(d−1)): eac h direction has diagonal
curv ature−1−cos 2π
5 =−2 cos 2 π
5 and neigh b or couplingcos π
5 with an ti-p erio dic t wist
eiπ =−1, yielding4(d−1)copies of the an ti-p erio dicC 5 sp ectrum and8(d−1)zero
mo des.
Fixe d lower-right blo ck(2≤j, l≤d, isomorphic toT Ω2d−2 (U(2d−2)/Sp(d−1))of dimen-
sion(d−1)(2d−3)): constan t acrossk, giving−L C5 ⊗I (d−1)(2d−3) and(d−1)(2d−3)
zero mo des.
T otal zero mo des:1+8(d−1)+(d−1)(2d−3) = 2d 2 +3d−4 = dim U(2d)−dim(Sp(1)×Sp(d−
1)). Lifting toC 5[Km]k eeps all in tra-cluster eigen v alues strictly negativ e (−m(1 + 2 cos 2π
5 ),
−m(1 + 2 cos2 π
5 ),−3m), yieldingµ c ≥3/5.
6 Univ ersal Benignness ofSU(6)/Sp(3)and Simply-Connected Cen-
tral Obstructions Bey ondπ 1
W e no w turn to thesimply-c onne cte d(π 1 = 0) compact symmetric spaces of T yp es AI and AI I:
SU(d)/SO(d) ={UU ⊤ :U∈SU(d)}={S∈SU(d) :S ⊤ =S}(dim = d(d+1)
2 −1),
and
SU(2d)/Sp(d) ={UΩ 2dU⊤ :U∈SU(2d)}={S∈SU(2d) :S ⊤ =−S,Pf(S) = +1}(dim =d(2d−1)−1),
whereΩ 2d = diag(J2, . . . , J2)has PfaanPf(Ω 2d) = +1andPf(UΩ 2dU⊤) = det(U) Pf(Ω2d) =
+1selects the iden tit y connected comp onen t of the t w o-comp onen t manifold{S∈SU(2d) :
S⊤ =−S}(Pf(S)∈ {+1,−1}). Notice that the scalar elemen te iαΩ2d has Pfaane idα, so it
lies inSU(2d)/Sp(d)if and only ife idα = +1, i.e.,α∈ 2π
d Z(realized explicitly b yU=e iα/2I2d ∈
SU(2d)).
Remark ably , this Pfaan constrain t splits simply-connected T yp e AI I in tob otha gen uinely
non-Hermitian, non-sphere univ ersally b enign space atd= 3(SU(6)/Sp(3),dim = 14)and
simply-connected cen tral-scalar traps for alld≥5:
Theorem 6.1(Simply-ConnectedSU(6)/Sp(3)Benignness and Cen tral-Scalar Obstructions).
EquipSU(2d)/Sp(d)andSU(d)/SO(d)with the c anonic al inner pr o duct⟨S 1, S2⟩=ℜtr(S †
1S2)
(c onstant ambient norms
√
2dand
√
d).
13

--- Page 14 ---
1.Universal Benignness ofSU(6)/Sp(3)(d= 3,dim = 14, Non-Hermitian):F or
every p airS 1, S2 ∈SU(6)/Sp(3), writing the eigenvalues ofS †
1S2 as(e iθk , eiθk )3
k=1 with
θ1 +θ 2 +θ 3 ≡0 (mod 2π)(fr omPf(S 1) = Pf(S 2) = +1) andx k = sin2(θk/2)∈[0,1],
with elementary symmetric p olynomialse 1 =x 1 +x 2 +x 3,e 2 =x 1x2 +x 2x3 +x 3x1,
e3 =x 1x2x3:
TSU(6)/Sp(3)(S1, S2) = 16
3 e1 − 40
9 e2
1 + 80
3 e2 −32e 3
= 8
9e1 + 64
9 e2 + 40
9
3X
k=1
xk(1−x k) + 32
3
X
cyc
x1x2(1−x 3)>0∀S 1 ̸=S 2.
(11)
Conse quently,SU(6)/Sp(3)is universal ly strict-sadd le b enign (µ c(SU(6)/Sp(3)) = 0) for
every c onne cte d weighte d gr aph and everyC 2 strictly incr e asing c onvexϕ(joiningSU(4)/Sp(2) ∼=
S5 atd= 2).
2.Gener al Cir culant Centr al-Sc alar Stability:L etN≥5ands≥1satisfy
sX
j=1
cos
2πj
N

1−cos
2πjq
N

>0∀q∈ {1, . . . , N−1},1+2
sX
j=1
cos
2πj
N

>0,
(12)
which holds unc onditional ly fors=⌊N/4⌋for everyN≥5. IfMadmitsS k =e 2πik/N S0 ∈
M(k∈Z N ), then the cluster-c onstant lift onC (s)
N [Km]is a critic al p oint with exact
Kr one cker-factor e d Hessian:
HessE id


inter =−m


sX
j=1
cos2πj
N LC(j)
N

 ⊗I dimM ,
HessE id


intr a =−m

1 + 2
sX
j=1
cos2πj
N

I(m−1)NdimM .
Every zer o eigenvalue (exact multiplicitydimM) is a pur e glob alSU-orbit symmetry mo de
(S k 7→US kU⊤ =e 2πik/N (US0U⊤)). Henc eSis a MorseBott strict spurious lo c al maxi-
mum, yieldingµ c(M)≥ 2s+1
N .
3.Simply-Conne cte d Obstructions for A l ld≥5(Both AI and AII):F or everyd≥5,
takingN=dands=⌊d/4⌋:
InSU(2d)/Sp(d)(π 1 = 0),U k =e iπk/dI2d ∈SU(2d)r e alizesS k =U kΩ2dU⊤
k =
e2πik/dΩ2d (Pf(S k) = +1), pr oving
µc

SU(2d)/Sp(d)

≥ 2⌊d/4⌋+ 1
d ≥ 3
7 (∀d≥5),
withµ c(SU(10)/Sp(5))≥3/5,µ c(SU(16)/Sp(8))≥5/8, andµ c(SU(24)/Sp(12))≥
7/12.
InSU(d)/SO(d)(π 1 = 0),U k =e iπk/d diag((−1)k,1, . . . ,1)∈SU(d)r e alizesS k =
UkU⊤
k =e 2πik/dId, pr oving
µc

SU(d)/SO(d)

≥ 2⌊d/4⌋+ 1
d ≥ 3
7 (∀d≥5),
withµ c(SU(5)/SO(5))≥3/5andµ c(SU(8)/SO(8))≥5/8(wher e asSU(2)/SO(2) ∼=
S2 hasµ c = 0).
14

--- Page 15 ---
4.Conformal-Hessian Sign Change at L ow R ank:OnSU(d)/SO(d)ford∈ {3,4}, the
p airS 1 =I d,S 2 = diag(eiθ, e−iθ,1, . . . ,1)(c= cosθ) ob eys
TSU(3)/SO(3) = 2
9(1−c)(7−10c)<0∀c∈
 7
10 ,1

,
TSU(4)/SO(4) = 1
2(1−c)(3−5c)<0∀c∈
3
5 ,1

,(13)
while onSU(8)/Sp(4)(d= 4),T SU(8)/Sp(4)(S1, S2)vanishes at thePf = +1c entr al p air
S2 =±iS 1.
Pr o of.P art 1 (SU(6)/Sp(3)).BySU(2d)-in v ariance and Y oula's sk ew-symmetric normal form,
an y pair(S 1, S2)∈(SU(2d)/Sp(d)) 2 can b e sim ultaneously brough t toS 1 = Ω 2d andS 2 =
diag(eiθ1 J2, . . . , eiθdJ2)with Pd
k=1 θk ≡0 (mod 2π)(sincePf(S 2) =e i Pθk = +1). W ritingc k =
cosθ k,s k = sinθ k,C= Pck,S= Psk,C 2 = Pc2
k, direct summation o v er the orthonormal
basis ofSkew 2d(C)yields
TU(2d)/Sp(d)(θ) = 2(d−C) 2 −2S 2 + 2(C−C 2),
and subtracting the single trace mo de 1
2d tr(S†V)Sfrom theddiagonal2×2blo c ks shiftsTb y
∆d(θ) = 2
d(C−2C 2) + 2
d2 C2.
A td= 3withθ 1 +θ 2 +θ 3 ≡0 (mod 2π), the elemen tary iden tit ysinθ 1 + sinθ 2 + sinθ 3 =
−4 sin θ1
2 sin θ2
2 sin θ3
2 giv esS 2 = 16x1x2x3 = 16e3. SubstitutingC= 3−2e 1,C 2 = 3−4e 1 +
4e2
1 −8e2, andS 2 = 16e3 in toT U(6)/Sp(3) +∆3 yields the rst line of (11), and expanding directly
conrms the second line. Sincex k ∈[0,1]andS 1 ̸=S 2 =⇒e 1 >0, ev ery term in the second
line is nonnegativ e and 8
9 e1 >0; Lemma 2.2 then giv esµ c(SU(6)/Sp(3)) = 0.
P arts 24 (Circulan t cen tral-scalar traps).SinceS k =e iαk S0 (α k = 2πk/N) is a scalar
m ultiple ofS 0, parallel transp ort iden tiesT Sk M={e iαk S0X:X∈m 0}wherem 0 ⊂suis the
xeddimM-dimensional tangen t subspace atS 0. Let{X a}dimM
a=1 b e an orthonormal basis ofm 0
underℜtr(X †
aXb) =δ ab, and setV k,a =e iαk S0Xa. Then ¨Sk,a(0) =V k,aS†
kVk,a =−e iαk S0X†
aXa,
so for ev ery neigh b orS j =e iαj S0:
ℜtr
¨S†
k,aSj

=−cos(α j −α k),ℜtr

V †
k,aVj,b

= cos(αj −α k)δ ab.
Because theC (s)
N neigh b or sum P
j∼k Sj =

2 Ps
r=1 cos 2πr
N

Sk is a real scalar m ultiple ofS k,
the Riemannian gradien t v anishes iden tically (ℜtr(V †
k,aSk) =ℜtr(X †
a) = 0). Summing o v er
C(s)
N [Km]immediately pro duces the exact Kronec k er-factored in ter-cluster and in tra-cluster Hes-
sians. Under (12), ev ery mo de is strictly negativ e except the constan t in ter-cluster subspace
1Nm ⊗m 0 of dimensiondimM. SinceU∈SUacts globally viaS k 7→US kU⊤ =e iαk (US0U⊤)
andSUacts transitiv ely onM, the global orbit throughShas dimension exactlydimM, ex-
haustingker HessE id. F ors=⌊N/4⌋(N≥5), w e ha v ecos 2π
N >0(strictly p ositiv ej= 1term,
where1−cos 2πq
N >0for all1≤q≤N−1) andcos 2πj
N ≥0for all2≤j≤s(with equalit y
cos π
2 = 0when4|Nandj=N/4), so (12) holds strictly for ev eryN≥5, and elemen tary
in teger division sho ws 2⌊d/4⌋+1
d ≥ 3
7 for alld≥5(minim um3/7atd= 7). Finally , (13) follo ws
b y substitutingθ= (θ,−θ,0, . . . ,0)in toT U(d)/O(d) + ∆d (v eried sym b olically in SymPy).
7 Cartan Landscap e Classication, V erication Arc hitecture, and
Op en Problems
T able 1 syn thesizes our b enign-v ersus-non-b enign classication across all sev en classical compact
T yp e I Cartan families and three exceptional symmetric spaces.
15

--- Page 16 ---
CHSS CI I FI I
SU6/Sp3
GrR
U-AI/AI I SU5/SO5 SU10/Sp5 SU8/SO8 SU16/Sp8
0
0.2
0.4
0.6
0 0 0 0
0.6 0.6 0.6 0.6 0.63 0.63
Lo w er b ound on thresholdµ c(M)
Benign (µ c = 0) Multiply-connected (π 1 ̸ = 0) Simply-connected (π 1 = 0)
Figure 2: The Cartan Symmetric Space Sync hronization Dic hotom y: univ ersal strict-saddle b e-
nignness (µ c = 0, teal) across all six irreducible compact Hermitian symmetric spaces (including
E6, E7), quaternionic Grassmannians [CI I], the exceptional Ca yley planeOP 2 =F 4/Spin(9)
[FI I], and simply-connectedSU(6)/Sp(3); v ersusµ c ≥3/5on m ultiply-connectedGr R(r, d)and
U-quotien ts (red), andµ c ≥3/55/8onsimply-c onne cte d(π 1 = 0) spaces via v alidPf = +1
cen tral-scalar circulan t trapsC (s)
d [Km]ford≥5(orange).
T able 1: Sync hronization landscap e classication across Cartan's compact symmetric spaces
(classical T yp e I families and three exceptional spaces).
Cartan T yp e Symmetric SpaceM π 1(M)Geometry ConformalT M Thresholdµ c(M)
AI I IGr C(r, d)(1≤r≤d−1)0Hermitian (β= 2)8( Ps2k)2>00(Thm. 3.1, 4.2)BDI(r= 2)Q d−2=fGrR(2, d)(d≥5)0Hermitian (a=d−4)8(s 41+s42) + 8as21s22>00(Thm. 3.1)DI I ISO(2d)/U(d)(d≥2)0Hermitian (a= 4)8 Ps4k+ 32P
j<ks2js2k>00(Thm. 3.1)CISp(d)/U(d)(d≥1)0Hermitian (a= 1)8 Ps4k+ 8P
j<ks2js2k>00(Thm. 3.1)EI I IE 6/(SO(10)·U(1)) 0Exc. Hermitian (a= 6)8(s 41+s42) + 48s21s22>00(Thm. 3.1)EVI IE 7/(E6·U(1)) 0Exc. Hermitian (a= 8)8 P3k=1s4k+ 64P
j<ks2js2k>00(Thm. 3.1)CI IGr H(r, d)(1≤r≤d−1)0Quaternionic (β= 4)16( Ps2k)2+ 8Ps2k(1−s2k)>00(Thm. 4.2)FI IOP 2=F4/Spin(9) 0Exc. Ca yley (β= 8)24 sin 2θ+ 8 sin4θ >00(Thm. 4.2)AI I(d= 2,3)SU(4)/Sp(2)∼=S5,SU(6)/Sp(3) 0Simply Connected>0globally ((11))0(Thm. 6.1)
BDI(unor.)Gr R(r, d)(1≤r≤d−1)Z 2 Real Pro j. (β= 1) Sign c hange≥3/5(Thm. 5.1)BDI(r≥3) fGrR(r, d)(3≤r≤d−3)0Orien ted Plüc k er Neg. near0(Prop. 4.3)Op en Pr oblem 7.2AI(U)U(d)/O(d)(d≥1)ZReal Lagrangian Sign c hange≥3/5(Thm. 5.2)AI I(U)U(2d)/Sp(d)(d≥1)ZSk ew-Sym. Unitary Sign c hange≥3/5(Thm. 5.2)
AI I(SU)SU(2d)/Sp(d)(d= 4vs.d≥5)0Simply Connected Zero at±iS 1(d= 4); trap (d≥5)OP 7.1(4);≥ 2⌊d/4⌋+1d (d≥5)
AI(SU)SU(d)/SO(d)(d= 2,34,≥5)0Simply ConnectedS 2(d= 2); neg. (d≥3)0(d= 2);OP 7.1(3,4);≥ 2⌊d/4⌋+1d (d≥5)
7.1 F ormal and Sym b olic V erication Arc hitecture
T o main tain strict transparency b et w een mac hine-c hec k ed algebraic reductions, exact com-
puter algebra, and analytic manifold pro ofs, our companion rep ository (https://github.com/
lluiseriksson/cartan- symmetric- space- synchronization, arc hiv ed underlean/,python/,
anddata/in the AIRR dep osit) separates four la y ers:
1.Standalone Zero-Mathlib Lean 4.36.0 (lean/CartanSymmetricSpaceSync.lean):25
Z-algebraic reduction theorems compiled with-DwarningAsError=trueand audited via
lean/AuditAxioms.lean(data/lean_axioms_audit.txt):zerosorryAx,zeroClassical.choice,
zeroLean.ofReduceBool, andzeroLean.trustCompiler. These formally certify the
p olydisk strict-p ositivit y forms (ranks2,3), DI I I/CI linear-term cancellations, Hermi-
tian eigenpro jection and short-ro ot annihilation iden tities, EI I I/EVI I dimension budgets,
the dimension-dcancellation in Theorem 4.2, the unied Hurwitz pro jectiv e iden tit y
(β∈ {1,2,4,8}) includingOP 2, the six-class Plüc k er coun ting iden tit y , allSO(d)and
U(d)/U(2d)orbit-dimension and blo c k-sum iden tities, the homogeneous in teger strict-
p ositivit y decomp osition (11) forSU(6)/Sp(3), the global 2⌊d/4⌋+1
d ≥ 3
7 b ound for all
16

--- Page 17 ---
d≥5, circulan t cen tral-trap p ositivit y , and the exact rational negativit y witnesses for
SU(3)/SO(3),SU(4)/SO(4), and fGrR(3,6)(−40/625 =−8/125).
2.AST-Audited Zero-Float SymPy V erier (scripts/verify_cartan_symmetric_sync.
py, dep ositpython/verify_cartan_symmetric_sync.py):P asses a strict AST audit
(ZERO_FLOAT_AST_CLEAN, zero oat literals, zeronumpy/scipy), certifying exact sym b olic
matrix iden tities for AI I I, BDI(r= 2), DI I I, CI, spin-1and bi-fundamen tal p olydisk el-
emen ts, Dyson completeness (β∈ {1,2,4}),Gr H(2,4), the full 27-dimensional Alb ert
algebraH 3(O)P eirce computation forOP 2, Plüc k er form ulas for fGrR(r, d)including
−8/125, explicit blo c k-decoupling andC 5[Km]sp ectrum onGr R(2,4), exact p olynomial
and6×6 Pf = +1matrix v erication (`1268/225`) ofSU(6)/Sp(3)p ositivit y , explicit
SU(d)/SU(2d)andPf = +1mem b ership of the cen tral-scalar traps ford∈ {5,6,8},
exact circulan t p ositivit y forN∈ {5,6,7,8,12}, and (13). Master certicate SHA-256:
3b13603f981a9a1a59db2c18007b714435ee65e0b2364022aed81a06d763a51c.
3.Analytic Manifold Argumen ts (T ext Pro ofs):Symmetric-space geo desic calculus,
Harish-ChandraMo oreW olf P olydisk Theorem, cen ter-stable manifold con v ergence, and
MorseBott normal h yp erb olicit y are pro v ed analytically in Sections 26.
4.Separated Seeded Numerical Exploration (scripts/adversarial_open_problems.
py, dep ositpython/adversarial_open_problems.py):Floating-p oin t Riemannian gra-
dien t ascen t onC 5, C6, C7 for Op en Problem 7.1 (SU(3)/SO(3)andSU(4)/SO(4)), strictly
excluded from an y pro v ed theorem.
7.2 Three Op en Problems for F uture Researc h
Op en Pr oblem7.1 (Lo w-Rank Simply-Connected T yp es AI and AI I:SU(3)/SO(3),SU(4)/SO(4),
andSU(8)/Sp(4)).By Theorem 6.1,SU(2)/SO(2) ∼= S2,SU(4)/Sp(2) ∼= S5, andSU(6)/Sp(3)
all ha v eµ c = 0, whereas b othSU(d)/SO(d)andSU(2d)/Sp(d)satisfyµ c ≥ 2⌊d/4⌋+1
d ≥ 3
7 for
alld≥5. This lea v es exactly three lo w-rank simply-connected spaces op en:SU(3)/SO(3)and
SU(4)/SO(4)(whereT M turns negativ e near sync hronization, y et seeded gradien t ascen t across
72 random initializations onC 5, C6, C7 indata/adversarial_open_problems.jsonfound0/72
traps), andSU(8)/Sp(4)(whereT M v anishes at thePf = +1cen tral pairS 2 =±iS 1). Are these
three spaces univ ersally b enign (µ c = 0), or do non-cen tral spurious lo cal maxima exist?
Op en Pr oblem7.2 (Orien ted Real Grassmannians fGrR(r, d)for3≤r≤d−3).By Prop o-
sition 4.3, the Plüc k er conformal-Hessian trace is strictly p ositiv e forr∈ {1,2}(S d−1 and
Qd−2) but strictly negativ e at small angles for all3≤r≤d−3(starting at fGrR(3,6)). Is
µc(fGrR(3,6)) = 0, or do spurious lo cal maxima emerge in the Plüc k er energy forr≥3?
Op en Pr oblem7.3 (Remaining Non-Hermitian Exceptional Compact Symmetric Spaces).W e
ha v e establishedµ c(M) = 0for three exceptional symmetric spaces: EI I I, EVI I (Theorem 3.1),
and FI I (OP 2 =F 4/Spin(9), Theorem 4.2). Determine the sync hronization thresholdµ c(M)for
the nine remaining non-Hermitian compact exceptional symmetric spaces:G 2/SO(4)(T yp e G),
F4/(Sp(3)·Sp(1))(FI),E 6/Sp(4)(EI),E 6/(SU(6)·SU(2))(EI I),E 6/F4 (EIV),E 7/SU(8)(EV),
E7/(SO(12)·SU(2))(EVI),E 8/SO(16)(EVI I I), andE 8/(E7 ·SU(2))(EIX)in particular,
whether the v e exceptional quaternion-Kähler W olf spaces (G, FI, EI I, EVI, EIX) are all
univ ersally b enign.
A c kno wledgemen ts and AI Assistance Disclosure
This man uscript, its standalone Lean 4.36.0 formalization, and its AST-audited zero-oat SymPy
v erication suite w ere dev elop ed b y Lluis Eriksson using Go ogle An tigra vit y autonomous re-
searc h to oling for conjecture exploration, exact sym b olic v erication, formal pro of engineering,
17

--- Page 18 ---
and t yp esetting. All mathematical claims, deriv ations, and v erication artifacts w ere audited
indep enden tly b y the author and screened b y cross-pro vider isolated fron tier mo dels prior to
arc hiv al dep osit.
References
[1] C. Criscitiello, Q. Reb jo c k, A. D. McRae, and N. Boumal,Synchr onization on cir cles
and spher es with nonline ar inter actions, SIAM J. Appl. Dyn. Syst., to app ear (2026),
arXiv:2405.18273.
[2] S.-Y. Ha, D. K o, and S. W. Ry o o,On the r elaxation dynamics of L ohe oscil lators on some
R iemannian manifolds, J. Stat. Ph ys.172(2018), 14271478.
[3] S. Helgason,Dier ential Ge ometry, Lie Gr oups, and Symmetric Sp ac es, A cademic Press,
New Y ork, 1978.
[4] A. K orán yi and J. A. W olf,R e alization of Hermitian symmetric sp ac es as gener alize d half-
planes, Ann. of Math. (2)81(1965), 265288.
[5] J. D. Lee, M. Simc ho witz, M. I. Jordan, and B. Rec h t,Gr adient desc ent only c onver ges to
minimizers, Pro c. 29th Conf. Learning Theory (COL T), PMLR49(2016), 12461257.
[6] S. Ling, R. Xu, and A. S. Bandeira,On the landsc ap e of synchr onization networks: A
p ersp e ctive fr om nonc onvex optimization, SIAM J. Optim.29(2019), no. 3, 18791907.
[7] O. Lo os,Bounde d Symmetric Domains and Jor dan Pairs, Univ ersit y of California, Irvine,
1977.
[8] J. Markdahl, J. Th un b erg, and J. Gonçalv es,A lmost glob al c onsensus on then-spher e, IEEE
T rans. Automat. Con trol63(2018), no. 6, 16641675.
[9] J. Markdahl, J. Th un b erg, and J. Gonçalv es,High-dimensional Kur amoto mo dels on Stiefel
manifolds synchr onize c omplex networks almost glob al ly, Automatica113(2020), 108736.
[10] J. Markdahl,Synchr onization on R iemannian manifolds: Multiply c onne cte d implies multi-
stable, IEEE T rans. Automat. Con trol66(2021), no. 9, 43114318.
[11] A. D. McRae and N. Boumal,Benign landsc ap es of low-dimensional r elaxations for ortho g-
onal synchr onization on gener al gr aphs, SIAM J. Optim.34(2024), no. 2, 14271454.
[12] I. P anageas and G. Piliouras,Gr adient desc ent only c onver ges to minimizers: Non-isolate d
critic al p oints and invariant r e gions, 8th Inno v ations in Theoretical Computer Science Conf.
(ITCS 2017), LIPIcs67, 2:12:12.
[13] A. Sarlette and R. Sepulc hre,Consensus optimization on manifolds, SIAM J. Con trol Op-
tim.48(2009), no. 1, 5676.
[14] A. T o wnsend, M. Stillman, and S. H. Strogatz,Dense networks that do not synchr onize and
sp arse ones that do, Chaos30(2020), 083142.
[15] J. A. W olf,Fine structur e of Hermitian symmetric sp ac es, inSymmetric Sp ac es, Marcel
Dekk er, New Y ork, 1972, pp. 271357.
18

# Exact Complete Entropic Ricci Curvature of All Finite-Dimensional Conditional Expectations, Entanglement-Drop Dichotomy, and Bound-Entanglement Breaking of PPT Collapse

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-162R2GHEFM9ZG8S4/](https://airr.science/papers/ARR-2026-162R2GHEFM9ZG8S4/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-162R2GHEFM9ZG8S4/ARR-2026-162R2GHEFM9ZG8S4-v1.pdf](https://airr.science/papers/ARR-2026-162R2GHEFM9ZG8S4/ARR-2026-162R2GHEFM9ZG8S4-v1.pdf)
- **AIRR Identifier:** `ARR-2026-162R2GHEFM9ZG8S4` (`v1`) · **Date:** `2026-12-05` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics, Mathematical Physics, Quantum Physics
- **Keywords:** entropic Ricci curvature, Carlen-Maas metric, Takesaki conditional expectations, Pimsner-Popa index, complete modified logarithmic Sobolev inequality, Kubo-Ando operator means, Ando inequality, bound entanglement, non-decomposable positive maps, Lean 4 formal verification
- **AIRR-RATING-1.4 Screening:** 6.77/10 (7★, n=3 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr2026162r2ghefm9zg8s4.v1](https://n2t.net/ark:/77985/a1arr2026162r2ghefm9zg8s4.v1)

## How to Cite

> Lluis Eriksson (2026). Exact Complete Entropic Ricci Curvature of All Finite-Dimensional Conditional Expectations, Entanglement-Drop Dichotomy, and Bound-Entanglement Breaking of PPT Collapse. AIRR.SCIENCE, ARR-2026-162R2GHEFM9ZG8S4 (v1). https://airr.science/papers/ARR-2026-162R2GHEFM9ZG8S4/

```bibtex
@article{arr_2026_162r2ghefm9zg8s4,
  author  = {Lluis Eriksson},
  title   = {{Exact Complete Entropic Ricci Curvature of All Finite-Dimensional Conditional Expectations, Entanglement-Drop Dichotomy, and Bound-Entanglement Breaking of PPT Collapse}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-162R2GHEFM9ZG8S4 (v1)},
  url     = {https://airr.science/papers/ARR-2026-162R2GHEFM9ZG8S4/},
}
```

## Abstract

We determine the exact complete entropic Ricci curvature (Carlen-Maas gradient-estimate constant GE_Lambda^cb(kappa, inf)) of the Lindblad generator L_{N,sigma} = E_{N,sigma} - id for every faithful conditional expectation E_{N,sigma}: M_d(C) -> N onto every finite-dimensional von Neumann subalgebra N ~= direct_sum_{alpha=1}^r (M_{n_alpha}(C) x I_{m_alpha}) subsetneq M_d(C) and every faithful invariant state sigma = direct_sum_{alpha=1}^r (tau_alpha x sigma_alpha). Specifically, L_{N,sigma} satisfies GE_Lambda^cb(1/2 + C_cb(E_{N,sigma}), inf) for every Kubo-Ando operator mean Lambda, and this constant is exact for every Kubo-Ando mean satisfying the boundary asymptotic lim_{w->0+} Lambda(wa,b)/Lambda(w,1) = b (in particular the logarithmic mean Lambda_log): kappa_CM^cb(E_{N,sigma} - id) = 1/2 + C_cb(E_{N,sigma}) = 1/2 + (sum_{alpha=1}^r Tr(sigma_alpha^{-1}))^{-1}. The proof combines four ingredients: (i) a Universal Non-Tracial Conserved-Weight Boundary Linearization Theorem bounding Carlen-Maas curvature above by right-weighted operator-valued Bakry-Emery curvature for arbitrary GNS-symmetric semigroups and entanglement classes C in {CQ, sep, PPT, cb}; (ii) a six-line Kraus-difference operator Cauchy-Schwarz inequality for the complete Pimsner-Popa index C_cb(E_{N,sigma}); (iii) a full-space bimodule orthogonality argument paired with an exact eigenbasis Fixed-Point Operator-Mean Identity valid for every Kubo-Ando mean Lambda; and (iv) an explicit sigma-weighted entangled matching witness. As immediate consequences, we universally improve the intertwining bound 1/2 + C_cb/(1 + C_cb) of Munch-Wirth-Zhang (2024, Prop. 3.14), sharpen the complete modified logarithmic Sobolev inequality to CMLSI(E_{N,sigma} - id) >= 1 + 2 C_cb(E_{N,sigma}), and completely resolve Open Problem 1 of Eriksson (2026, ARR-2026-22F89RHN339RRRCD) on non-tracial depolarizing semigroups L_sigma. Second, we classify entanglement-assisted curvature drops across C in {CQ, sep, PPT, cb}: exact PPT/separable/CQ collapse 1/2 + (1 + sum_alpha p_{min,alpha}^{-1})^{-1} for all commutative subalgebras; universal zero drop when n_alpha >= m_alpha for all alpha; and a complete tracial zero-drop dichotomy. Finally, on the minimal non-commutative strict-drop algebra N = M_2(C) x I_3 (d=6), an exact pure-integer embedding of the 3x3 Tiles UPB bound-entangled state into C^6 x C^3 breaks PPT collapse: 11/18 = kappa_CM^cb <= kappa_CM^PPT <= 1854220191/2994434263 < 31/50 < 9/14 = kappa_CM^sep = kappa_CM^CQ, closing over 74.45% of the gap and certifying that E_{M_2(C) x I_3}^* - (1/6)id is positive non-decomposable. Machine-checked in standalone Init-only Lean 4.36.0 (28 theorems, 0 sorry, 0 native_decide) and AST-audited zero-float SymPy (ZERO_FLOAT_AST_CLEAN, master_sha256: 4f002999a71d29b003218ff82c7d9dc3466c6032317a8a219230fcb239b919fd). Public MIT repository: https://github.com/lluiseriksson/universal-condexp-entropic-ricci (v1.0.1).

## Full Text

Exact Complete Entropic Ricci Curvature of All
Finite-Dimensional Conditional Expectations,
Entanglement-Drop Dichotomy, and
Bound-Entanglement Breaking of PPT Collapse
Lluis Eriksson
Independent Researcher, ¨Ostersund, Sweden
editor@airr.science
December 2026
Abstract
We determine the exact complete entropic Ricci curvature (Carlen–Maas gradient-estimate
constant GEcb
Λ (κ, ∞)) of the Lindblad generator LN ,σ = EN ,σ −id for every faithful condi-
tional expectation EN,σ : Md(C) →N onto every finite-dimensional von Neumann subalgebra
N ∼= Lr
α=1(Mnα(C) ⊗Imα) ⊊Md(C) and every faithful invariant state σ = Lr
α=1(τα ⊗σα).
Specifically, LN,σ satisfies GEcb
Λ
 1
2 + Ccb(EN ,σ), ∞

for every Kubo–Ando operator mean Λ,
and this constant is exact for every Kubo–Ando mean satisfying the boundary asymptotic
limw→0+ Λ(wa, b)/Λ(w, 1) = b (in particular the logarithmic mean Λlog):
κcb
CM
EN,σ −id

= 1
2 + Ccb(EN ,σ) = 1
2 +
1
Pr
α=1 Tr(σ−1
α ).
The proof combines four ingredients: (i) a Universal Non-Tracial Conserved-Weight Boundary
Linearization Theorem bounding Carlen–Maas curvature above by right-weighted operator-valued
Bakry–´Emery curvature for arbitrary GNS-symmetric semigroups and entanglement classes
C ∈{CQ, sep, PPT, cb}; (ii) a six-line Kraus-difference operator Cauchy–Schwarz inequality
for the complete Pimsner–Popa index Ccb(EN ,σ); (iii) a full-space bimodule orthogonality
argument paired with an exact eigenbasis Fixed-Point Operator-Mean Identity valid for every
Kubo–Ando mean Λ; and (iv) an explicit σ-weighted entangled matching witness. As immediate
consequences, we universally improve the intertwining bound 1
2 +
Ccb
1+Ccb of M¨unch–Wirth–
Zhang (2024, Prop. 3.14), sharpen the complete modified logarithmic Sobolev inequality to
CMLSI(EN,σ −id) ≥1 + 2Ccb(EN,σ), and completely resolve Open Problem 1 of Eriksson (2026)
on non-tracial depolarizing semigroups Lσ.
Second, we classify entanglement-assisted curvature drops across C ∈{CQ, sep, PPT, cb}.
For every commutative subalgebra N = Lr
α=1 CImα (tracial or non-tracial), blockwise co-CP
decomposability forces exact PPT/separable/CQ collapse: κPPT
CM = κsep
CM = κCQ
CM = 1
2 +
1 +
P
α p−1
min,α
−1. For general subalgebras N = L
α(Mnα(C) ⊗Imα), we prove zero ancilla drop
(κcb
CM = κPPT
CM
= κsep
CM = κCQ
CM =
1
2 + Ccb) whenever nα ≥mα for all α (both tracial and
non-tracial), and a complete tracial zero-drop dichotomy showing strict drop κcb
CM < κsep
CM =
κCQ
CM = 1
2 +
C
1+C if and only if some nα < mα. Finally, on the minimal non-commutative
strict-drop algebra N = M2(C) ⊗I3 (d = 6), we construct an exact pure-integer embedding of
the 3 × 3 Tiles UPB bound-entangled state into C6 ⊗C3 that breaks PPT collapse:
11
18 = κcb
CM ≤κPPT
CM ≤1,854,220,191
2,994,434,263 < 31
50 < 9
14 = κsep
CM = κCQ
CM,
closing over 74.45% of the entanglement gap and certifying that E∗
M2(C)⊗I3 −1
6 id is positive non-
decomposable. All operator-theoretic proofs are established analytically; exact finite-dimensional
matrix Choi, co-CP, PPT LDL⊤PSD, and trace witnesses are certified in AST-audited zero-float
1
AIRR.SCIENCE  ·  ARR-2026-162R2GHEFM9ZG8S4 v1  [Mathematics]  5 Dec 2026


SymPy; and all downstream scalar rational reductions, the list-combinatorial Pimsner–Popa
dichotomy, and the final rational certificate inequalities are machine-checked in standalone
Lean 4.36.0 (28 theorems, zero sorry, zero native decide).
Keywords: Entropic Ricci curvature; Carlen–Maas gradient estimate; Takesaki conditional
expectations; Pimsner–Popa index; complete modified logarithmic Sobolev inequality; bound
entanglement; non-decomposable positive maps; Lean 4 formal verification.
1
Introduction
Quantum optimal transport and noncommutative Ricci curvature lower bounds, pioneered by Carlen
and Maas [2, 3, 4] and extended to tensorized/complete gradient estimates by Datta–Rouz´e [5],
Gao–Rouz´e [7], Wirth–Zhang [12], and M¨unch–Wirth–Zhang [9], provide a geometric framework
for proving sharp decay rates of relative entropy via the complete modified logarithmic Sobolev
inequality (CMLSI). A central open challenge in this theory has been determining the exact complete
entropic Ricci curvature κcb
CM(L) of fundamental finite-dimensional quantum Markov semigroups
(QMS), and understanding how ancilla entanglement—separable, positive partial transpose (PPT),
or arbitrary—modifies the optimal curvature constant.
For conditional-expectation generators LN,σ = EN,σ −id onto a finite-dimensional von Neumann
subalgebra N ⊊Md(C) preserving a faithful state σ, Gao and Rouz´e [7] established the universal
baseline GEcb(1
2, ∞) (implying CMLSI ≥1). Using intertwining estimates for the complete Pimsner–
Popa index [10] Ccb(EN,σ), M¨unch, Wirth, and Zhang [9, Proposition 3.14] improved this universally
to
κcb
CM
EN,σ −id

≥1
2 +
Ccb(EN,σ)
1 + Ccb(EN,σ),
(1)
yielding CMLSI(EN,σ −id) ≥1 +
2Ccb
1+Ccb . Recently, for the special case of tracial depolarizing
semigroups N = CId, σ = Id/d (where Ccb = 1/d2 and single-system C = 1/d), Eriksson [6] proved
that the true complete curvature is strictly larger than (1), establishing κcb
CM = 1
2 + 1
d2 < 1
2 +
1
d+1 =
κPPT
CM = κsep
CM = κCQ
CM, while leaving open the non-tracial depolarizing case Lσ (Open Problem 1
of [6]) as well as general Takesaki conditional expectations EN,σ onto arbitrary non-commutative
subalgebras.
Main results.
In this paper we completely solve the complete curvature problem for all finite-
dimensional faithful conditional expectations EN,σ and uncover a three-phase entanglement hierarchy
governed by the block structure of N:
1. Universal Non-Tracial Boundary Linearization (Theorem 2.1):
For any finite-
dimensional GNS-symmetric QMS L (tracial or non-tracial σ) and every entanglement
class C ∈{CQ, sep, PPT, cb}, a conserved-weight classical flag construction ρw = w(σ ⊗
Ik
k ) ⊗|0⟩⟨0| + (1 −w)ρ ⊗|1⟩⟨1| preserves class membership and linearizes the skewed
GNS Carlen–Maas Hessian onto right-weighted operator-valued Bakry–´Emery curvature
as w →0+, proving κC
CM,Λ(L) ≤κC
BE,R(L) ≤κC
BE(L) for every Kubo–Ando mean satisfying
limw→0+ Λ(wa, b)/Λ(w, 1) = b.
2. Exact Complete Curvature of Every Finite-Dimensional Conditional Expectation
(Theorem 3.3): By Takesaki’s theorem [11], every faithful conditional expectation onto
N ∼= Lr
α=1(Mnα(C) ⊗Imα) has the form EN,σ(X) = L
α Trmα((Inα ⊗σα)PαXPα) ⊗Imα with
σα ∈D+(Cmα). We prove GEcb
Λ
 1
2 + Ccb(EN,σ), ∞

for every Kubo–Ando operator mean Λ [8],
and exact equality for every Λ with the boundary asymptotic of Theorem 2.1 (in particular
Λlog):
κcb
CM,Λ
EN,σ −id

= 1
2 + Ccb(EN,σ) = 1
2 +
1
Pr
α=1 Tr(σ−1
α ).
2


In particular, this strictly improves (1) for every proper subalgebra N ⊊Md(C) (Corollary 3.4),
sharpens CMLSI(EN,σ −id) ≥1 + 2Ccb(EN,σ) (Corollary 3.5), and completely resolves Open
Problem 1 of [6] for non-tracial depolarizing semigroups (Corollary 3.6).
3. Commutative PPT Collapse and Complete Zero-Drop Dichotomy (Theorem 4.1):
For every commutative subalgebra N = L
α CImα (tracial or non-tracial), blockwise co-CP
decomposability proves exact PPT/separable/CQ collapse κPPT
CM = κsep
CM = κCQ
CM = 1
2 +
1 +
P
α p−1
min,α
−1. For arbitrary N = L
α(Mnα(C) ⊗Imα), we prove zero ancilla drop (κcb
CM =
κPPT
CM = κsep
CM = κCQ
CM = 1
2 + Ccb) whenever nα ≥mα for every block α (both tracial and non-
tracial), and a complete tracial dichotomy showing strict drop κcb
CM < 1
2 +
C
1+C = κsep
CM = κCQ
CM
(with C =
P
α mα min(nα, mα)
−1) if and only if some nα < mα.
4. Bound-Entanglement Breaking of PPT Collapse (Theorem 4.2): Does PPT collapse
κPPT
CM = κsep
CM extend beyond commutative subalgebras? We prove the answer is no. On the
minimal non-commutative strict-drop algebra N = M2(C) ⊗I3 (d = 6, where 1 < n < m), an
explicit pure-integer 6 × 3 embedding of the 3 × 3 Tiles UPB bound-entangled state [1] into
C6 ⊗C3 proves
11
18 = κcb
CM ≤κPPT
CM ≤1,854,220,191
2,994,434,263 < 31
50 < 9
14 = κsep
CM = κCQ
CM,
ruling out 74.45% of the gap and certifying that the Pimsner–Popa map E∗
M2(C)⊗I3 −1
6 id is
positive yet non-decomposable.
2
Preliminaries and Universal Non-Tracial Boundary Linearization
Let Md(C) be equipped with the Hilbert–Schmidt inner product ⟨A, B⟩HS = Tr(A∗B) and let D+(Cd)
denote the set of faithful density matrices. A finite-dimensional QMS Pt = etL is GNS-symmetric
(satisfies quantum detailed balance) with respect to σ ∈D+(Cd) if Tr(σA∗L(B)) = Tr(σL(A)∗B)
for all A, B ∈Md(C). By Alicki’s theorem and the Carlen–Maas differential calculus [3, 4], L
admits a balanced Lindblad representation
L(X) =
X
j∈J
e+ωj/2
V ∗
j XVj −1
2{V ∗
j Vj, X}

,
(2)
where J carries an involution j 7→j′ with Vj′ = V ∗
j , ωj′ = −ωj, and the modular eigenvector
condition σVjσ−1 = e+ωjVj (equivalently [Vj, log σ] = −ωjVj). For any ancilla dimension k ≥1,
the tensorized generator Lk = L ⊗idk has jump operators V (k)
j
= Vj ⊗Ik with the same Bohr
frequencies ωj and invariant states σ ⊗ρA.
Let Λ : (0, ∞)2 →(0, ∞) be a symmetric, positively homogeneous Kubo–Ando operator
mean [8] normalized by Λ(1, 1) = 1, with the logarithmic mean Λlog(a, b) = (a −b)/(log a −log b)
corresponding to classical relative entropy. For commuting positive operators Lρ(A) = ρA and
Rρ(A) = Aρ on Mdk(C), the skewed Carlen–Maas action functional at ρ ∈D+(Cd ⊗Ck) and
X ∈Mdk(C) is
AΛ,σ(ρ, X) := 1
2
X
j∈J
D
[V (k)
j
, X], Λ
e−ωj/2Lρ, e+ωj/2Rρ

[V (k)
j
, X]
E
HS.
(3)
Under our modular convention σVjσ−1 = e+ωjVj, for X = log ρ −log(σ ⊗ρA) the eigenbasis
entries of [V (k)
j
, X] carry log λb −log λa +ωj = −
log(e−ωj/2λa)−log(e+ωj/2λb)

, so when Λ = Λlog,
Alog,σ(ρ, log ρ−log(σ⊗ρA)) = −Tr(L∗
k(ρ)(log ρ−log(σ⊗ρA))) recovers the exact entropy production.
Following Carlen–Maas [4] and Wirth–Zhang [12], Lk satisfies the Λ-gradient estimate GEΛ(κ, ∞)
on a class Ck ⊆D+(Cd ⊗Ck) if for every ρ ∈Ck, every Hermitian X = X∗∈Mdk(C), and all t ≥0,
AΛ,σ
ρ, Pt,kX

≤e−2κt AΛ,σ
P ∗
t,kρ, X

.
(4)
3


Differentiating (4) at t = 0 yields the infinitesimal Hessian inequality
BΛ,σ(ρ, X) := −1
2
d
dt


t=0
AΛ,σ(ρ, Pt,kX) + 1
2DρAΛ,σ(ρ, X)

L∗
k(ρ)

≥κ AΛ,σ(ρ, X).
(5)
We consider four nested entanglement classes Ck ⊆D+(Cd ⊗Ck): classical–quantum states CQk
(classical on the ancilla Ck, quantum on the system Cd, i.e., ρ = Pk
i=1 qiρi ⊗|i⟩⟨i| with qi > 0,
ρi ∈D+(Cd)), separable states sepk, PPT states PPTk (ρTA ≥0), and all bipartite states cbk =
D+(Cd ⊗Ck). Note that each class Ck is closed under P ∗
t,k and under adjoining a classical flag qubit
on the ancilla. We denote by κC
CM,Λ(L) the supremum of κ ∈R for which (5) holds across all k ≥1,
all ρ ∈Ck, and all X = X∗∈Mdk(C) (with κC
CM := κC
CM,log).
For arbitrary (not necessarily Hermitian) X ∈Mdk(C), define the right-weighted Bakry–´Emery
action functional
AR,σ(ρ, X) := 1
2
X
j∈J
e+ωj/2 Tr
ρ [V (k)
j
, X]∗[V (k)
j
, X]

,
(6)
and the corresponding right-weighted Hessian
BR,σ(ρ, X) := −1
2
d
dt


t=0
AR,σ(ρ, Pt,kX) + 1
2 AR,σ
L∗
k(ρ), X

,
(7)
with κC
BE,R(L) := infk≥1 infρ∈Ck infX∈Mdk(C), AR,σ(ρ,X)>0 BR,σ(ρ, X)/AR,σ(ρ, X). Note that when
X = X∗is Hermitian, the involution j 7→j′ (Vj′ = V ∗
j , ωj′ = −ωj, [Vj′, X] = −[Vj, X]∗)
shows that AR,σ(ρ, X) coincides with the symmetrized arithmetic-mean functional Aam,σ(ρ, X) =
1
4
P
j
e−ωj/2 Tr(ρ[V (k)
j
, X][V (k)
j
, X]∗) + e+ωj/2 Tr(ρ[V (k)
j
, X]∗[V (k)
j
, X])

, so κC
BE,R(L) ≤κC
BE(L)
(where κC
BE restricts (6)–(7) to Hermitian X = X∗).
Theorem 2.1 (Universal Non-Tracial Conserved-Weight Boundary Linearization). Let L be any
finite-dimensional GNS-symmetric QMS with faithful invariant state σ ∈D+(Cd), and let Λ be any
Kubo–Ando operator mean satisfying the boundary asymptotic limw→0+ Λ(wa, b)/Λ(w, 1) = b for all
a, b > 0 (for instance Λlog(wa, b) =
b
log(1/w)(1 + O(
1
log(1/w)))). Then for every entanglement class
C ∈{CQ, sep, PPT, cb},
κC
CM,Λ(L) ≤κC
BE,R(L) ≤κC
BE(L).
(8)
Proof. Fix any k ≥1, any full-rank state ρ ∈Ck, and any (possibly non-Hermitian) operator
X ∈Mdk(C) with AR,σ(ρ, X) > 0. Adjoin a classical flag qubit C2 to the ancilla so the enlarged
ancilla has dimension 2k, and for w ∈(0, 1) define the block-diagonal bipartite state
ρw := w

σ ⊗Ik
k

⊗|0⟩⟨0| + (1 −w) ρ ⊗|1⟩⟨1| ∈D+(Cd ⊗C2k),
(9)
together with the Hermitian off-diagonal perturbation
ΨX := X ⊗|0⟩⟨1| + X∗⊗|1⟩⟨0| = Ψ∗
X.
(10)
Because σ ⊗Ik
k is a product state and the flag qubit |0⟩⟨0|, |1⟩⟨1| is classical on the ancilla
side, ρw ∈C2k whenever ρ ∈Ck for every C ∈{CQ, sep, PPT, cb}. Moreover, L∗
2k(ρw) = (1 −
w)L∗
k(ρ) ⊗|1⟩⟨1| leaves the |0⟩⟨0| block strictly invariant (conserving the boundary weight w), and
[V (2k)
j
, ΨX] = [V (k)
j
, X] ⊗|0⟩⟨1| + [V (k)
j
, X∗] ⊗|1⟩⟨0| is purely off-diagonal between the two blocks.
Let ρ0 := σ ⊗Ik
k have eigenvalues {µu} ⊂[µmin, µmax] ⊂(0, ∞) and ρ have eigenvalues {λv} ⊂
[λmin, λmax] ⊂(0, ∞). In the block-diagonal eigenbasis of ρw, the (0, 1)-block of [V (2k)
j
, ΨX] pairs left
eigenvalue e−ωj/2wµu with right eigenvalue e+ωj/2(1 −w)λv, while the (1, 0)-block pairs e−ωj/2(1 −
w)λv with e+ωj/2wµu. By symmetry of Λ, the (1, 0)-block weight equals Λ(e+ωj/2wµu, e−ωj/2(1 −
4


w)λv). Dividing by Λ(w, 1) and taking w →0+, the boundary asymptotic Λ(wa, b)/Λ(w, 1) →b
yields
lim
w→0+
AΛ,σ(ρw, ΨX)
Λ(w, 1)
= 1
2
X
j∈J

e+ωj/2 Tr
ρ[V (k)
j
, X]∗[V (k)
j
, X]

+ e−ωj/2 Tr
ρ[V (k)
j
, X∗][V (k)
j
, X∗]∗
.
Applying the involution j 7→j′ (Vj′ = V ∗
j , ωj′ = −ωj, [Vj′, X∗] = −[Vj, X]∗) to the second term
shows that both terms are identical, so
lim
w→0+
AΛ,σ(ρw, ΨX)
Λ(w, 1)
=
X
j∈J
e+ωj/2 Tr
ρ[V (k)
j
, X]∗[V (k)
j
, X]

= 2 AR,σ(ρ, X).
For the Fr´echet derivative DρAΛ,σ(ρw, ΨX)[L∗
2k(ρw)], observe that for each fixed a > 0, the
functions fw,a(b) := Λ(wa, b)/Λ(w, 1) are concave in b ∈(0, ∞) (by concavity of Kubo–Ando
means) and converge pointwise as w →0+ to the linear function b 7→b. For concave functions on
(0, ∞), pointwise convergence to a differentiable limit forces uniform convergence of all difference
quotients (fw,a(b1)−fw,a(b2))/(b1 −b2) →1 (and derivatives f′
w,a(b) →1) on every compact interval
[c1, c2] ⊂(0, ∞) (by the standard squeeze inequality f′
w,a(b + δ) ≤fw,a(b+δ)−fw,a(b)
δ
≤f′
w,a(b) ≤
fw,a(b)−fw,a(b−δ)
δ
). Since L∗
2k(ρw) acts solely on the |1⟩⟨1| block where ρ is full rank, the Daleckii–Krein
formula for the Fr´echet derivative of the matrix function b 7→fw,a(b) at (1−w)ρ converges uniformly
as w →0+ to the derivative of b 7→b, i.e., DρAΛ,σ(ρw, ΨX)[L∗
2k(ρw)]/Λ(w, 1) →2 AR,σ(L∗
k(ρ), X).
Likewise, −1
2
d
dt|t=0AΛ,σ(ρw, Pt,2kΨX)/Λ(w, 1) →−2 · 1
2
d
dt|t=0AR,σ(ρ, Pt,kX). Taking the ratio gives
lim
w→0+
BΛ,σ(ρw, ΨX)
AΛ,σ(ρw, ΨX) = BR,σ(ρ, X)
AR,σ(ρ, X).
(11)
Because ΨX = Ψ∗
X is Hermitian and ρw ∈C2k, the left-hand side of (11) is bounded below by
κC
CM,Λ(L) for every w ∈(0, 1). Taking the infimum over all k ≥1, ρ ∈Ck, and X ∈Mdk(C)
proves (8).
3
Exact Complete Curvature of All Conditional Expectations
Let N ⊊Md(C) be any proper finite-dimensional von Neumann subalgebra. By Wedderburn’s
theorem there is a unitary decomposition
Cd =
r
M
α=1
Cnα ⊗Cmα
,
N =
r
M
α=1
Mnα(C) ⊗Imα

,
r
X
α=1
nαmα = d,
(12)
with orthogonal central projections Pα. By Takesaki’s theorem [11], every faithful conditional
expectation EN,σ : Md(C) →N preserving a faithful state σ = Lr
α=1(τα⊗σα) (where σα ∈D+(Cmα)
has trace 1 and eigenvalues sα,1, . . . , sα,mα > 0, and τα ∈Mnα(C) is strictly positive definite, τα > 0,
with P
α Tr(τα) = 1) takes the explicit form
EN,σ(X) =
r
M
α=1
Trmα
(Inα ⊗σα)PαXPα

⊗Imα,
E∗
N,σ(ρ) =
r
M
α=1
Trmα(PαρPα) ⊗σα.
(13)
Notice that EN,σ depends only on the multiplicity states {σα}r
α=1 and is independent of {τα}. We
denote ρfix := (E∗
N,σ ⊗idk)(ρ) and define the fundamental spectral invariant
Mσ(N) :=
r
X
α=1
Tr(σ−1
α ) =
r
X
α=1
mα
X
p=1
1
sα,p
,
Ccb(EN,σ) :=
1
Mσ(N).
(14)
Because N ⊊Md(C), either r ≥2 or some mα ≥2, whence Mσ(N) ≥2 and 0 < Ccb(EN,σ) ≤1
2.
In the tracial case (σα = Imα/mα), Mσ(N) = Pr
α=1 m2
α.
5


Lemma 3.1 (Kraus-Difference Operator Cauchy–Schwarz Inequality). For every faithful Takesaki
conditional expectation EN,σ:
(i) The complete Pimsner–Popa index equals Ccb(EN,σ) = Mσ(N)−1, i.e., c = Mσ(N)−1 is the
largest constant such that E∗
N,σ −c id is completely positive.
(ii) For every ancilla dimension k ≥1, every state ρ ∈D+(Cd ⊗Ck), and every Y ∈ker(EN,σ ⊗
idk),
Tr(ρY Y ∗) ≤
Mσ(N) −1

Tr(ρfixY Y ∗)
and
Tr(ρY ∗Y ) ≤
Mσ(N) −1

Tr(ρfixY ∗Y ).
(15)
Proof. (i) The Choi operator of E∗
N,σ on Cd ⊗Cd vanishes on off-diagonal blocks and in the
block-diagonal subspace equals
J(E∗
N,σ) =
r
M
α=1
|Φnα⟩⟨Φnα| ⊗(σα ⊗Imα)

,
|Φnα⟩=
nα
X
u=1
|u⟩⊗|u⟩,
whereas the Choi operator of id is |Φd⟩⟨Φd| with |Φd⟩= Lr
α=1(|Φnα⟩⊗|Φmα⟩). Because |Φnα⟩is
unnormalized (∥Φnα∥2 = nα), its rank-one Moore–Penrose pseudoinverse satisfies (|Φnα⟩⟨Φnα|)+ =
n−2
α |Φnα⟩⟨Φnα|, whence ⟨Φnα|(|Φnα⟩⟨Φnα|)+|Φnα⟩= 1. Since |Φd⟩lies in the range of J(E∗
N,σ), the
largest c > 0 with J(E∗
N,σ) ≥c |Φd⟩⟨Φd| is given by
c−1 = ⟨Φd|J(E∗
N,σ)+|Φd⟩=
r
X
α=1
⟨Φmα|(σ−1
α ⊗Imα)|Φmα⟩=
r
X
α=1
Tr(σ−1
α ) = Mσ(N).
(ii) By (i), the completely positive map E∗
N,σ−c id (c = Mσ(N)−1) admits a Kraus decomposition
E∗
N,σ(ρ) = c ρ + P
ℓHℓρH∗
ℓwith P
ℓH∗
ℓHℓ= (1 −c)Id (trace-preserving). Dualizing, EN,σ(X) =
c X + P
ℓH∗
ℓXHℓ. For any Y ∈ker(EN,σ ⊗idk) we therefore have c Y = −P
ℓ(H∗
ℓ⊗Ik)Y (Hℓ⊗Ik).
Left-multiplying by ρ1/2 yields
c ρ1/2Y = −
X
ℓ
ρ1/2(H∗
ℓ⊗Ik)Y
Hℓ⊗Ik

.
Forming the block row A =

ρ1/2(H∗
ℓ⊗Ik)Y

ℓand block column B =

Hℓ⊗Ik

ℓ, we have
B∗B = P
ℓ(H∗
ℓHℓ⊗Ik) = (1 −c)Idk, so the operator inequality (AB)(AB)∗≤∥B∗B∥op AA∗
(equivalently ∥AB∥2
HS ≤∥A∥2
HS∥B∗B∥op) gives
c2 Tr(ρY Y ∗) = Tr
(cρ1/2Y )(cρ1/2Y )∗
≤(1 −c)
X
ℓ
Tr
ρ(H∗
ℓ⊗Ik)Y Y ∗(Hℓ⊗Ik)

= (1 −c)

Tr(ρfixY Y ∗) −c Tr(ρY Y ∗)

.
Since c2 + c(1 −c) = c, rearranging gives c Tr(ρY Y ∗) ≤(1 −c) Tr(ρfixY Y ∗), i.e., Tr(ρY Y ∗) ≤
(c−1 −1) Tr(ρfixY Y ∗). Replacing Y by Y ∗∈ker(EN,σ ⊗idk) gives the second inequality in (15).
Now diagonalize each σα = Pmα
p=1 sα,p|p⟩⟨p| and define the balanced Lindblad jump operators
for LN,σ = EN,σ −id in the convention (2) by
Lα,p,q := (sα,psα,q)1/4 Inα ⊗|p⟩⟨q|

on block α,
e−ωα,p,q/2 :=
rsα,q
sα,p
(16)
for α ∈{1, . . . , r} and 1 ≤p, q ≤mα. One verifies immediately that σLα,p,qσ−1 = sα,p
sα,q Lα,p,q =
e+ωα,p,qLα,p,q, L∗
α,p,q = Lα,q,p, and
X
α,p,q
e+ωα,p,q/2
L∗
α,p,qXLα,p,q −1
2{L∗
α,p,qLα,p,q, X}

= EN,σ(X) −X,
6


with matching skewed action functional (3):
AΛ,σ(ρ, X) = 1
2
X
α,p,q
D
[L(k)
α,p,q, X], Λ
e−ωα,p,q/2Lρ, e+ωα,p,q/2Rρ

[L(k)
α,p,q, X]
E
HS.
(17)
Define the linear derivation map TN,σ : Mdk(C) →L
α,p,q Mdk(C) on the full space Mdk(C) by
(TN,σX)α,p,q :=
1
√
2[L(k)
α,p,q, X], and set Lskew
ρ
:= L
α,p,q e−ωα,p,q/2Lρ and Rskew
ρ
:= L
α,p,q e+ωα,p,q/2Rρ.
Then AΛ,σ(ρ, X) = ⟨TN,σX, Λ(Lskew
ρ
, Rskew
ρ
)TN,σX⟩for all X ∈Mdk(C).
Lemma 3.2 (Skewed Commutator Trace Identities and Fixed-Point Operator-Mean Identity). For
every k ≥1, every ρ ∈D+(Cd ⊗Ck), and every Y ∈ker(EN,σ ⊗idk):
(i) Skewed commutator trace identities:
⟨TN,σY, Lskew
ρ
TN,σY ⟩= 1
2 Tr(ρfixY Y ∗) + 1
2 Tr(ρY Y ∗),
(18)
⟨TN,σY, Rskew
ρ
TN,σY ⟩= AR,σ(ρ, Y ) = 1
2 Tr(ρfixY ∗Y ) + 1
2 Tr(ρY ∗Y ).
(19)
(ii) Fixed-point operator-mean identity: For every symmetric positively homogeneous Kubo–
Ando operator mean Λ,
AΛ,σ(ρfix, Y ) =

Y, Λ(Lρfix, Rρfix) Y

HS.
(20)
Proof. (i) Expanding 1
2
P
α,p,q e−ωα,p,q/2 Tr(ρ[L(k)
α,p,q, Y ][L(k)
α,p,q, Y ]∗) using e−ωα,p,q/2(sα,psα,q)1/2 =
sα,q:
 The LY Y ∗L∗sum has
e−ωα,p,q/2L(k)∗
α,p,qρL(k)
α,p,q = sα,q(Inα ⊗|q⟩⟨p| ⊗Ik)ρ(Inα ⊗|p⟩⟨q| ⊗Ik),
which sums over α, p, q to L
α Trmα
(Pα ⊗Ik)ρ(Pα ⊗Ik)

⊗σα = ρfix, giving
X
α,p,q
e−ωα,p,q/2 Tr
ρL(k)
α,p,qY Y ∗L(k)∗
α,p,q

= Tr(ρfixY Y ∗).
 The Y LL∗Y ∗sum has P
α,p,q sα,q(Inα ⊗|p⟩⟨p|) = P
α Pα = Id, yielding Tr(ρY Y ∗).
 The cross terms −2ℜP
α,p,q sα,q Tr(ρ(I ⊗|p⟩⟨q|)Y (I ⊗|q⟩⟨p|)Y ∗) equal −2ℜTr(ρ(EN,σ ⊗
idk)(Y )Y ∗) = 0 because Y ∈ker(EN,σ ⊗idk).
Multiplying by 1
2 yields (18), and the adjoint calculation gives (19).
(ii) Diagonalize ρfix = Lr
α=1(ρα ⊗σα) (where ρα = Trmα((Pα ⊗Ik)ρ(Pα ⊗Ik)) ∈M+
nαk
acts on Cnα ⊗Ck) in an orthonormal eigenbasis |α, u, p⟩:= |α, u⟩⊗|p⟩with u ∈{1, . . . , nαk},
ρα|α, u⟩= λα,u|α, u⟩(λα,u > 0), so ρfix|α, u, p⟩= λα,usα,p|α, u, p⟩. In this basis, Y ∈ker(EN,σ ⊗idk)
is equivalent to the diagonal-block vanishing condition
mα
X
p=1
sα,p Y(α,u,p),(α,v,p) = 0
∀α, ∀u, v ∈{1, . . . , nαk}.
(21)
The ((α, u, r), (β, v, c)) matrix entry of [L(k)
γ,a,b, Y ] is
δγαδra(sα,asα,b)1/4Y(α,u,b),(β,v,c) −δγβδcb(sβ,asβ,b)1/4Y(α,u,r),(β,v,a).
Evaluating the skewed mean Λ(e−ωγ,a,b/2λα,usα,r, e+ωγ,a,b/2λβ,vsβ,c) on each of the three resulting
sums:
7


1. First squared term (γ = α, r = a): The skewed eigenvalue pair is
q sα,b
sα,a λα,usα,a,
qsα,a
sα,b λβ,vsβ,c

=
rsα,a
sα,b
λα,usα,b, λβ,vsβ,c

.
By positive homogeneity of Λ, the factor
p
sα,a/sα,b pulls outside and multiplies the amplitude
square √sα,asα,b to give sα,a. Summing over a = 1, . . . , mα (using P
a sα,a = 1) leaves
X
α,β,u,v,b,c
Λ(λα,usα,b, λβ,vsβ,c) |Y(α,u,b),(β,v,c)|2 = ⟨Y, Λ(Lρfix, Rρfix)Y ⟩HS.
2. Second squared term (γ = β, c = b):
Symmetrically, the skewed eigenvalue pair equals
p
sβ,b/sβ,a (λα,usα,r, λβ,vsβ,a), so the pulled-out factor multiplies √sβ,asβ,b to sβ,b, and summing
over b again gives ⟨Y, Λ(Lρfix, Rρfix)Y ⟩HS.
3. Cross term (γ = α = β, r = a, c = b): The skewed pair is √sα,asα,b(λα,u, λα,v), pulling out
√sα,asα,b and multiplying the amplitude product √sα,asα,b to sα,asα,b. Thus the cross term
factors completely into
−2
X
α,u,v
Λ(λα,u, λα,v)


mα
X
a=1
sα,aY(α,u,a),(α,v,a)


2
= 0
by (21).
Multiplying the sum of the two identical squared terms by the prefactor 1
2 proves (20).
Theorem 3.3 (Exact Complete Entropic Ricci Curvature of All Finite-Dimensional Conditional
Expectations). Let N ∼= Lr
α=1(Mnα(C) ⊗Imα) ⊊Md(C) be any proper finite-dimensional von
Neumann subalgebra and EN,σ any faithful Takesaki conditional expectation (13). Then for every
Kubo–Ando operator mean Λ, LN,σ = EN,σ −id satisfies the complete gradient estimate GEcb
Λ
 1
2 +
Ccb(EN,σ), ∞

. Moreover, for every Λ satisfying the boundary asymptotic of Theorem 2.1 (in
particular Λlog), this constant is exact:
κcb
CM,Λ
EN,σ −id

= 1
2 + Ccb(EN,σ) = 1
2 +
1
Pr
α=1 Tr(σ−1
α ).
(22)
Proof. Step 1 (Lower bound for every Kubo–Ando mean Λ, without subspace compression). Take
any k ≥1, any ρ ∈D+(Cd ⊗Ck), and any X ∈Mdk(C).
Decompose X = N + Y where
N := (EN,σ⊗idk)(X) ∈N ⊗Mk(C) and Y := X−N ∈ker(EN,σ⊗idk). Because every jump operator
Lα,p,q ∈N ′ commutes with N, we have TN,σX = TN,σY and AΛ,σ(ρ, Pt,kX) = e−2tAΛ,σ(ρ, Y ) for
all t ≥0, while P ∗
t,kρ = (1 −e−t)ρfix + e−tρ.
Crucially, by the bimodule property of the conditional expectation EN,σ ⊗idk,
Tr(ρfixNY ∗) = Tr
ρ (EN,σ ⊗idk)(NY ∗)

= Tr
ρ N (EN,σ ⊗idk)(Y ∗)

= 0,
so Tr(ρfixXX∗) = Tr(ρfixNN∗) + Tr(ρfixY Y ∗) ≥Tr(ρfixY Y ∗), and identically Tr(ρfixX∗X) ≥
Tr(ρfixY ∗Y ). Combining Lemma 3.1(ii) with Lemma 3.2(i) and letting M := Mσ(N) = C−1
cb ≥2,
we obtain for every X ∈Mdk(C):
⟨TN,σX, Lskew
ρ
TN,σX⟩= ⟨TN,σY, Lskew
ρ
TN,σY ⟩
≤M
2 Tr(ρfixY Y ∗) ≤M
2 Tr(ρfixXX∗) = M
2 ⟨X, LρfixX⟩HS,
and identically ⟨TN,σX, Rskew
ρ
TN,σX⟩≤M
2 ⟨X, RρfixX⟩HS. Thus the operator inequalities
T ∗
N,σLskew
ρ
TN,σ ≤M
2 Lρfix,
T ∗
N,σRskew
ρ
TN,σ ≤M
2 Rρfix
(23)
8


hold on the full Hilbert space Mdk(C) with no subspace restriction. Applying Ando’s transformer
inequality [8, Theorem 3.5] (T ∗Λ(A, B)T ≤Λ(T ∗AT, T ∗BT) for any linear map T) together with
operator monotonicity and positive homogeneity of Λ directly on Mdk(C), and evaluating at
Y ∈ker(EN,σ ⊗idk) via Lemma 3.2(ii), yields
AΛ,σ(ρ, Y ) =

Y, T ∗
N,σΛ(Lskew
ρ
, Rskew
ρ
)TN,σ Y

≤

Y, Λ
T ∗
N,σLskew
ρ
TN,σ, T ∗
N,σRskew
ρ
TN,σ

Y

≤M
2

Y, Λ(Lρfix, Rρfix) Y

HS = M
2 AΛ,σ(ρfix, Y ).
(24)
By joint concavity of Kubo–Ando means [8], AΛ,σ((1−e−t)ρfix +e−tρ, Y ) ≥(1−e−t)AΛ,σ(ρfix, Y )+
e−tAΛ,σ(ρ, Y ). Substituting (24) (i.e., AΛ,σ(ρfix, Y ) ≥
2
M AΛ,σ(ρ, Y ) = 2Ccb AΛ,σ(ρ, Y )) gives
AΛ,σ(P ∗
t,kρ, Y ) ≥

2Ccb(1 −e−t) + e−t
AΛ,σ(ρ, Y ) =

2Ccb + (1 −2Ccb)e−t
AΛ,σ(ρ, Y ).
Since 2Ccb ∈(0, 1], weighted AM–GM yields 2Ccb + (1 −2Ccb)e−t ≥e−(1−2Ccb)t. Multiplying by
e−2t gives
AΛ,σ(ρ, Pt,kX) = e−2tAΛ,σ(ρ, Y ) ≤e−(1+2Ccb)t AΛ,σ(P ∗
t,kρ, X) = e−2( 1
2 +Ccb)t AΛ,σ(P ∗
t,kρ, X)
for all t ≥0, proving GEcb
Λ (1
2 + Ccb, ∞).
Step 2 (Exact matching upper bound). Take ancilla dimension k = d and fix the first basis vector
|1⟩∈Cnα in every block α ∈{1, . . . , r}. Set mtot := Pr
α=1 mα, define the maximally entangled
subspace state |Ωsub⟩:= m−1/2
tot
Pr
α=1
Pmα
p=1 |α, 1, p⟩⊗|α, 1, p⟩∈Cd ⊗Cd, regularized to full rank
by ρε := (1 −ε)|Ωsub⟩⟨Ωsub| + ε Id2
d2 , and define the σ-weighted unnormalized vector
|w⟩:=
r
X
α=1
mα
X
p=1
1
sα,p
|α, 1, p⟩⊗|α, 1, p⟩.
Pick any basis vector |e∗⟩= |α∗, 1, p∗⟩⊗|α∗, 1, p∗⟩, and set A := |e∗⟩⟨w| and Xcb
N,σ := A −(EN,σ ⊗
idd)(A) ∈ker(EN,σ ⊗idd). Direct computation gives
(EN,σ ⊗idd)(A) =
|1⟩⟨1|nα∗⊗Imα∗

⊗|α∗, 1, p∗⟩⟨α∗, 1, p∗|,
so ⟨Ωsub|Xcb∗
N,σXcb
N,σ|Ωsub⟩= m−1
tot(Mσ(N) −1)2 while Tr((E∗
N,σ ⊗idd)(|Ωsub⟩⟨Ωsub|)Xcb∗
N,σXcb
N,σ) =
m−1
tot(Mσ(N) −1). Hence λ :=
Tr(ρεX∗X)
Tr(ρε,fixX∗X) →Mσ(N) −1 as ε →0+. By Lemma 3.2(i) Eq. (19),
for any X ∈ker(EN,σ ⊗idk) (where Pt,kX = e−tX and L∗
k(ρ) = ρfix −ρ), the right-weighted
Bakry–´Emery curvature ratio equals
BR,σ(ρ, X)
AR,σ(ρ, X) = 1 + 1
2
2 Tr(ρfixX∗X) −
Tr(ρfixX∗X) + Tr(ρX∗X)

Tr(ρfixX∗X) + Tr(ρX∗X)
=
3 + λ
2(1 + λ) = 1
2 +
1
1 + λ. (25)
Evaluating (25) at λ →Mσ(N)−1 yields κcb
BE,R(EN,σ −id) ≤1
2 +
1
Mσ(N) = 1
2 +Ccb(EN,σ). Applying
Theorem 2.1 completes the proof of (22).
Corollary 3.4 (Universal Strict Improvement over M¨unch–Wirth–Zhang 2024). For every proper
finite-dimensional von Neumann subalgebra N ⊊Md(C) and every faithful conditional expectation
EN,σ,
1
2 < 1
2 +
Ccb(EN,σ)
1 + Ccb(EN,σ) < 1
2 + Ccb(EN,σ) = κcb
CM
EN,σ −id

,
with strict gap ∆MWZ =
C2
cb
1+Ccb > 0. In particular, for any r-block pinching N = Lr
α=1 Mnα(C)
(mα = 1, r ≥2), κcb
CM = 1
2 + 1
r (reaching κcb
CM = 1 for r = 2, versus 5
6 in [9]).
9


Corollary 3.5 (Universally Sharpened CMLSI Lower Bound). By the Carlen–Maas/Datta–Rouz´e
Ricci-to-MLSI implication (GEcb
log(κ, ∞) =⇒CMLSI ≥2κ [4, 5, 12]), every finite-dimensional
faithful conditional expectation satisfies
CMLSI
EN,σ −id

≥1 + 2Ccb(EN,σ) = 1 +
2
Pr
α=1 Tr(σ−1
α ),
strictly improving both Gao–Rouz´e’s 1 [7] and M¨unch–Wirth–Zhang’s 1 +
2Ccb
1+Ccb [9] (and recovering
the optimal constant CMLSI ≥2 for every 2-block pinching).
Corollary 3.6 (Complete Resolution of Open Problem 1 of [6]). For any non-tracial depolarizing
semigroup Lσ(X) = Tr(σX)Id −X (N = CId, d ≥2, σ ∈D+(Cd) with pmin := λmin(σ) > 0),
combining Theorem 3.3 with Theorem 4.1(a) below gives the exact non-tracial Carlen–Maas curvature
hierarchy
κcb
CM(Lσ) = 1
2 +
1
Tr(σ−1) < 1
2 +
pmin
1 + pmin
= κPPT
CM (Lσ) = κsep
CM(Lσ) = κCQ
CM(Lσ),
(26)
where strictness holds universally because Tr(σ−1) = p−1
min + P
i̸=imin p−1
i
> p−1
min + 1.
4
Commutative PPT Collapse, Zero-Drop Dichotomy, and Bound-
Entanglement Breaking
We now classify the entanglement-restricted curvatures κC
CM(EN,σ −id) for C ∈{CQ, sep, PPT, cb}.
Let C(EN,σ) denote the single-system (positive, non-complete) Pimsner–Popa constant, i.e., the
largest c > 0 such that E∗
N,σ −c id is positive (equivalently ρfix ≥c ρ for all ρ ∈D+(Cd)). When
E∗
N,σ −c id is merely positive (not CP), Lemma 3.1(ii)’s Kraus-difference cancellation is unavailable,
and the direct operator inequality Tr(ρY Y ∗) ≤c−1 Tr(ρfixY Y ∗) yields action constant 1+c−1
2
rather
than c−1
2 , producing κ = 1
2 +
c
1+c instead of 1
2 + c.
Theorem 4.1 (Commutative PPT Collapse and Complete Zero-Drop Dichotomy). (a) Exact
PPT/Separable/CQ Collapse
for
All
Commutative
Subalgebras:
Let N
=
Lr
α=1 CImα ⊊Md(C) (nα = 1 for all α) with faithful block states σα ∈D+(Cmα) and
minimal eigenvalues pmin,α := λmin(σα) > 0. Set Smin := Pr
α=1 p−1
min,α. Then for every PPT
state ρ ∈PPTk, (E∗
N,σ ⊗idk)(ρ) ≥S−1
min ρ. Consequently:
 If mα = 1 for all α (maximal pinching, r = d), there is zero entanglement drop: κcb
CM =
κPPT
CM = κsep
CM = κCQ
CM = 1
2 + 1
d.
 If mα ≥2 for at least one block α, there is exact PPT/separable/CQ collapse with strict
entanglement drop:
κcb
CM(EN,σ −id) = 1
2 +
1
Mσ(N) < 1
2 +
1
1 + Smin
= κPPT
CM = κsep
CM = κCQ
CM.
(27)
In the tracial case (σα = Imα/mα), Smin = P
α mα = d, giving 1
2 +
1
P
α m2α < 1
2 +
1
d+1.
(b) Universal Zero-Drop Criterion and Complete Tracial Dichotomy:
Let N
=
Lr
α=1(Mnα(C) ⊗Imα) ⊊Md(C) with faithful conditional expectation EN,σ.
 Universal zero-drop regime (nα ≥mα for all α, tracial or non-tracial σ):
κcb
CM(EN,σ −id) = κPPT
CM = κsep
CM = κCQ
CM = 1
2 +
1
Mσ(N).
(28)
10


 Tracial strict-drop regime (σα = Imα/mα and ∃α : nα < mα, equivalently S1 :=
P
α mα min(nα, mα) < Mcb := P
α m2
α):
κcb
CM(EN −id) = 1
2 +
1
Mcb
< 1
2 +
1
1 + S1
= κsep
CM(EN −id) = κCQ
CM(EN −id).
(29)
Proof. (a) Block-pinching + co-CP decomposability. For any positive weights tα > 0 with Pr
α=1 tα =
1, operator Cauchy–Schwarz on block projections gives Pr
α=1 t−1
α (Pα ⊗Ik)ρ(Pα ⊗Ik) ≥ρ for every
ρ ≥0. Inside each block α, the conditional expectation restricts to the non-tracial depolarizing
channel Φ∗
α(ρα) = Tr(ρα)σα. The partial transpose of its difference map (Φ∗
α −pmin,α id) ◦T
has Choi operator σα ⊗Imα −pmin,αFmα (where Fmα is the swap operator with eigenvalues ±1),
which is positive semidefinite because σα ⊗Imα ≥pmin,αIm2α ≥pmin,αFmα. Hence Φ∗
α −pmin,α id is
co-completely positive (co-CP) on each block, so for every ρ ∈PPTk,
(E∗
N,σ ⊗idk)(ρ) =
r
X
α=1
(Φ∗
α ⊗idk)
(Pα ⊗Ik)ρ(Pα ⊗Ik)

≥
r
X
α=1
pmin,α(Pα ⊗Ik)ρ(Pα ⊗Ik).
Choosing tα := p−1
min,α/Smin yields (E∗
N,σ ⊗idk)(ρ) ≥S−1
minρ for all ρ ∈PPTk. Using the exact
same full-space bimodule decomposition X = N + Y as in Theorem 3.3 Step 1 together with
Lemma 3.2(i), we obtain T ∗
N,σLskew
ρ
TN,σ ≤1+Smin
2
Lρfix and T ∗
N,σRskew
ρ
TN,σ ≤1+Smin
2
Rρfix on all
of Mdk(C). Repeating Step 1 of Theorem 3.3 with action constant C = 1+Smin
2
proves κPPT
CM ≥
1
2 +
1
1+Smin .
When mα = 1 for all α, nα = mα = 1 falls under the zero-drop criterion of part (b) below, giving
κCQ
CM ≤1
2 + 1
d = κcb
CM. When mα∗≥2 for some block α∗, let |vα⟩∈Cmα be a unit eigenvector of
σα with eigenvalue pmin,α, set the pure single-system state |ψ⟩:= P
α
√tα |vα⟩(tα = p−1
min,α/Smin),
so ρ = |ψ⟩⟨ψ| has ρfix = P
α tασα, and observe that ρfix|ψ⟩= P
α tαpmin,α
√tα|vα⟩= S−1
min|ψ⟩
because tαpmin,α = S−1
min is independent of α. Choose a unit vector |uα∗⟩⊥|vα∗⟩in block α∗(which
exists precisely because mα∗≥2) and set X := |uα∗⟩⟨ψ|. Because uα∗⊥vα∗in the eigenbasis of
σα∗, EN,σ(X) = 0, while Tr(ρX∗X) = ⟨ψ|ψ⟩2 = 1 and Tr(ρfixX∗X) = ⟨ψ|ρfix|ψ⟩= S−1
min, giving
exact ratio λ = Smin at k = 1. Applying (25) and Theorem 2.1 to the full-rank regularization
ρε = (1 −ε)ρ + εId/d ∈CQ1 and letting ε →0+ yields κCQ
CM ≤1
2 +
1
1+Smin . Strictness in (27)
holds because in every block with mα ≥2, Tr(σ−1
α ) −p−1
min,α = P
p̸=p∗α s−1
α,p > 1 (where p∗
α indexes a
minimal eigenvalue sα,p∗α = pmin,α and every other sα,p < 1), whence Mσ(N) > Smin + 1.
(b) Universal zero-drop (nα ≥mα for all α, arbitrary faithful σ). Because nα ≥mα in every block
α, we can embed the σ-weighted witness of Theorem 3.3 Step 2 directly inside Cnα ⊗Cmα with no
ancilla (k = 1): set mtot := P
α mα, define the unit vector |ψ⟩:= m−1/2
tot
Pr
α=1
Pmα
p=1 |α, p, p⟩∈Cd
and the unnormalized vector |w⟩:= Pr
α=1
Pmα
p=1 s−1
α,p|α, p, p⟩∈Cd, pick |e∗⟩:= |α∗, 1, 1⟩, and set
A := |e∗⟩⟨w| and X := A−EN,σ(A) ∈ker(EN,σ). Direct calculation gives EN,σ(A) = |1⟩⟨1|nα∗⊗Imα∗,
so for ρ = |ψ⟩⟨ψ| we obtain Tr(ρX∗X) = m−1
tot(Mσ(N) −1)2 and Tr(ρfixX∗X) = m−1
tot(Mσ(N) −1),
attaining exact λ = Mσ(N)−1 at k = 1. Applying (25) and Theorem 2.1 to ρε = (1−ε)ρ+εId/d ∈
CQ1 as ε →0+ yields κCQ
CM ≤1
2 + Mσ(N)−1 = κcb
CM, proving (28).
Tracial strict-drop (σα = Imα/mα, ∃α∗: nα∗< mα∗). For each block α, the single-system
partial-trace map ρα 7→Trmα(ρα) ⊗Imα
mα has optimal positivity constant (mα min(nα, mα))−1 by
the Schmidt decomposition of a pure state |ψα⟩∈Cnα ⊗Cmα (maximal Schmidt rank min(nα, mα)).
By block-pinching with weights tα = mα min(nα, mα)/S1, (E∗
N ⊗idk)(ρ) ≥S−1
1 ρ for all separable
ρ ∈sepk, which by the full-space argument of Theorem 3.3 Step 1 proves κsep
CM ≥
1
2 +
1
1+S1 .
Because nα∗< mα∗, mα∗min(nα∗, mα∗) = mα∗nα∗≤mα∗(mα∗−1) = m2
α∗−mα∗≤m2
α∗−2,
so Mcb ≥S1 + 2 > S1 + 1, giving strict separation 1
2 +
1
Mcb < 1
2 +
1
1+S1 . For the matching
CQ upper bound, let |ϕα⟩∈Cnα ⊗Cmα have maximal Schmidt rank rα := min(nα, mα) with
equal Schmidt coefficients r−1/2
α
, and choose a unit vector |u∗⟩∈Cmα∗orthogonal to the nα∗-
dimensional right Schmidt support of |ϕα∗⟩(which exists precisely because nα∗< mα∗). Setting
|ψ⟩:= P
α
p
mαrα/S1 |ϕα⟩and X := (|1⟩nα∗⊗|u∗⟩)⟨ψ| satisfies EN (X) = 0 and attains λ = S1 at
k = 1; regularizing ρε = (1 −ε)|ψ⟩⟨ψ| + εId/d ∈CQ1 as ε →0+ proves κCQ
CM ≤1
2 +
1
1+S1 .
11


0.5
0.6
0.7
0.8
0.9
1.0
Entropic Ricci Curvature Lower Bound κ
Pinch ℂ2 (d = 2)
M2 ⊕ℂ (d = 3)
Pinch ℂ3 (d = 3)
Pinch ℂ4 (d = 4)
M2 ⊗I2 (d = 4)
NT Depol σ = (0.7, 0.3)
I2 ⊕I1 (d = 3)
NT I2(0.7, 0.3) ⊕I1
NT M2 ⊗I2(0.8, 0.2)
I2 ⊕I2 (d = 4)
M2 ⊗I3 (d = 6)
NT Depol σ = (0.5, 0.3, 0.2)
1
2
(a) Universal Improvement over MWZ24 & Entanglement Drop
MWZ24 bound 1
2 +
Ccb
1 + Ccb
Exact κcb
CM = 1
2 + Ccb (Thm. 3.3)
Exact κsep
CM = κCQ
CM (strict drop)
Tiles UPB PPT bound on M2 ⊗I3
1
2
3
4
5
Kept factor dimension n in = Mn(ℂ) ⊗Im
2
3
4
5
Traced multiplicity m ≥2
3
4 < 5
6
PPT = Sep
11
18 < 3
4
PPT = Sep
9
16 < 7
10
PPT = Sep
27
50 < 2
3
PPT = Sep
3
4
0 drop
11
18 < 9
14
PPT < Sep
9
16 < 11
18
BE regime
27
50 < 13
22
BE regime
3
4
0 drop
11
18
0 drop
9
16 < 15
26
BE regime
27
50 < 9
16
BE regime
3
4
0 drop
11
18
0 drop
9
16
0 drop
27
50 < 23
42
BE regime
3
4
0 drop
11
18
0 drop
9
16
0 drop
27
50
0 drop
(b) Exact (n, m) Phase Diagram for Mn ⊗Im
Zero Drop (n ≥m, Thm. 4.1)
PPT Collapse (n = 1 < m)
Non-Decomp. (1 < n < m; ⋆ Thm. 4.2)
Figure 1: (a) Exact complete entropic Ricci curvature κcb
CM =
1
2 + Ccb (Theorem 3.3, blue
circles) versus the intertwining lower bound 1
2 +
Ccb
1+Ccb of M¨unch–Wirth–Zhang [9] (gray squares)
and exact κsep
CM = κCQ
CM (red diamonds) across all 12 formally certified tracial and non-tracial
Takesaki subalgebras. (b) Complete (n, m) phase diagram of single-block partial-trace conditional
expectations EMn(C)⊗Im (m ≥2), showing the staircase boundary between Zero Drop (n ≥m,
Theorem 4.1(b)), Commutative PPT Collapse (n = 1 < m, Theorem 4.1(a)), and the Non-
Decomposable Bound-Entanglement regime (1 < n < m, highlighted at (2, 3) by Theorem 4.2).
Figure 1 visualizes both the universal strict improvement over M¨unch–Wirth–Zhang (2024)
across 12 certified Takesaki subalgebras and the complete (n, m) phase diagram for single-block
partial-trace expectations EMn(C)⊗Im.
In the non-commutative strict-drop regime 1 < nα < mα, the single-block conditional expecta-
tion EMn(C)⊗Im is no longer commutative, so the co-CP decomposability proof of Theorem 4.1(a)
fails. Remarkably, PPT bound entanglement genuinely breaks PPT collapse.
Theorem 4.2 (Bound-Entanglement Breaking of PPT Collapse on EM2(C)⊗I3). Consider the
minimal non-commutative strict-drop algebra N = M2(C) ⊗I3 ⊊M6(C) (d = 6, Ccb = 1
9, C = 1
6),
for which κcb
CM = 11
18 and κsep
CM = κCQ
CM = 9
14. Equip C6 = C2 ⊗C3 with lexicographic computational
basis |a, b⟩(a ∈{0, 1}, b ∈{0, 1, 2}, row index 3a + b) and C6 ⊗C3 with lexicographic basis |a, b, c⟩
(c ∈{0, 1, 2}, index 9a + 3b + c). Let ρTiles ∈D(C3 ⊗C3) be the rank-4 PPT bound-entangled
state orthogonal to the 3 × 3 Tiles unextendible product basis [1], and define the pure-integer 6 × 3
embedding matrix
Vint =








7
−15
−82
−5
1
−55
−8
7
7
23
92
−8
56
12
−6
79
−33
11








∈Z6×3,
giving the unnormalized bipartite state ˜ρPPT := (Vint ⊗I3)ρTiles(V ⊤
int ⊗I3) on C6 ⊗C3. Then:
(i) Both ˜ρPPT ≥0 and its partial transpose ˜ρTC
PPT ≥0 have exact rank 4 (certified via zero-float
rational LDL⊤factorization).
(ii) With |e0⟩= |0, 0, 0⟩and the pure-integer kernel witness Xint := |e0⟩⟨vint| −(EM2⊗I3 ⊗
12


id3)(|e0⟩⟨vint|) ∈ker(EM2⊗I3 ⊗id3), where
vint = (9, −534, 558, −162, 896, −1000, 88, −664, 770,
27, −88, 16, −105, 183, −8, 12, −148, −17)⊤∈Z18,
the exact right-weighted Bakry–´Emery ratio satisfies
λTiles :=
Tr(˜ρPPTX∗
intXint)
Tr(˜ρPPT,fixX∗
intXint) = 5,274,862,407
714,006,119 ≈7.3877 > 6 =
1
C(EM2⊗I3),
which by (25) and Theorem 2.1 certifies the strict breaking of PPT collapse:
11
18 = κcb
CM ≤κPPT
CM
≤1,854,220,191
2,994,434,263 ≈0.619222 < 31
50 <
9
14 = κsep
CM = κCQ
CM,
(30)
closing strictly more than 74.45% of the gap
9
14 −11
18 = 2
63.
(iii) Consequently, the positive map Φ := E∗
M2(C)⊗I3 −1
6 id6 is non-decomposable (Φ cannot be
written as Φ1 + Φ2 ◦T with Φ1, Φ2 completely positive).
Proof. The 3 × 3 Tiles UPB consists of the five orthonormal product vectors |ψ0⟩= |0⟩⊗|0⟩−|1⟩
√
2 ,
|ψ1⟩= |2⟩⊗|1⟩−|2⟩
√
2
, |ψ2⟩= |0⟩−|1⟩
√
2
⊗|2⟩, |ψ3⟩= |1⟩−|2⟩
√
2
⊗|0⟩, and |ψ4⟩= |0⟩+|1⟩+|2⟩
√
3
⊗|0⟩+|1⟩+|2⟩
√
3
, and
ρTiles = 1
4(I9 −P4
j=0 |ψj⟩⟨ψj|) has exact rational entries in Z/72. Because Vint ⊗I3 acts locally on
the first factor, ˜ρPPT inherits both positivity and PPT invariance from ρTiles; both ˜ρPPT and ˜ρTC
PPT
are independently verified PSD (rank 4) by exact rational LDL⊤pivoting with zero floating-point
arithmetic. Direct exact rational matrix multiplication yields λTiles = 5,274,862,407
714,006,119
> 6, hence
κPPT
BE,R ≤
3+λTiles
2(1+λTiles) = 1,854,220,191
2,994,434,263. Applying Theorem 2.1 to ρε = (1 −ε)
˜ρPPT
Tr ˜ρPPT + ε I18
18 ∈PPT3
gives κPPT
CM ≤1,854,220,191
2,994,434,263, establishing (30). Finally, if Φ = E∗
M2⊗I3 −1
6 id6 were decomposable, then
(Φ ⊗id3)(˜ρPPT) ≥0 would hold for every PPT state, implying Tr(˜ρPPTX∗X) ≤6 Tr(˜ρPPT,fixX∗X)
for all X, contradicting λTiles > 6.
Remark 4.3 (Epistemic scope of the PPT lower inequality). We emphasize that Theorem 4.2
proves 11
18 = κcb
CM ≤κPPT
CM ≤1,854,220,191
2,994,434,263 < 31
50 <
9
14 = κsep
CM = κCQ
CM, establishing a strict separation
between κPPT
CM and κsep
CM (breaking PPT collapse). Determining whether κPPT
CM > 11
18 strictly or
whether higher-dimensional PPT bound-entangled states can push κPPT
CM arbitrarily close to 11
18
remains open (Open Problem 6.1).
5
Verification Architecture: Analytic Proofs, Zero-Float SymPy,
and Lean 4
To keep the epistemic boundary completely transparent, our verification architecture separates
three complementary layers:
1. Analytic operator-theoretic proofs (Sections 2–4): The Hilbert-space and operator-mean
arguments—boundary linearization (Theorem 2.1), Kraus-difference operator Cauchy–Schwarz
(Lemma 3.1), the Fixed-Point Operator-Mean Identity (Lemma 3.2), Ando’s inequality on
the full space Mdk(C) (Theorem 3.3), blockwise co-CP decomposability (Theorem 4.1), and
non-decomposability (Theorem 4.2(iii))—are proved analytically on paper.
2. AST-Audited Zero-Float SymPy (verify zero float.py): All finite-dimensional exact
rational matrix computations—exact rational LDL⊤Choi PSD certification for all 12 Takesaki
benchmarks (d ≤6), single-system k = 1 dichotomy witnesses, blockwise co-CP PSD checks for 5
13


102
103
104
Boundary-weight parameter log(1/w) (logarithmic, w →0 + )
0.68
0.70
0.72
0.74
0.76
0.78
0.80
Carlen--Maas Hessian Ratio log , σ(ρw, ΨX)/log , σ(ρw, ΨX)
Exact gap 27
1300
κPPT
CM = κCQ
CM = 19
26
κcb
CM = 71
100
(a) Non-Tracial σ (d = 2, σ = diag(0.7, 0.3)): Open Prob. 1
CQ witness log , σ/log , σ →19
26
Entangled witness log , σ/log , σ →71
100
MWZ24 bound 163
242 ≈0.6736
0.60
0.61
0.62
0.63
0.64
0.65
Entropic Ricci Curvature κ on M2(ℂ) ⊗I3 −id (d = 6)
MWZ24
3
5 = 0.6000
Exact κcb
CM
11
18 ≈0.6111
Tiles UPB PPT UB
≈0.61922 < 31
50
Exact κsep
CM = κCQ
CM
9
14 ≈0.6429
74.45% of gap ruled out!
κPPT
CM
(b) Bound-Entanglement Breaking of PPT Collapse (Thm. 4.2)
0
2
4
6
8
10
Exact Bakry--Émery Ratio λ = Tr(ρX † X)/Tr(ρfixX † X)
Sep/CQ (1/C)
Tiles UPB (λTiles)
Entangled (1/Ccb)
6 (exact)
7.3877 (exact rat.)
9 (exact)
Figure 2: (a) Direct numerical verification of Theorem 2.1 and Corollary 3.6 (Open Problem 1
of [6]) on the non-tracial qubit depolarizing semigroup Lσ (σ = diag(0.7, 0.3)): the exact skewed
Carlen–Maas Hessian ratio Blog,σ(ρw, ΨX)/Alog,σ(ρw, ΨX) converges smoothly as log(1/w) →∞
onto κPPT
CM = κCQ
CM = 19
26 (red) and κcb
CM =
71
100 (blue), exposing the exact entanglement gap
27
1300.
(b) Exact rational hierarchy certified by Theorem 4.2 on EM2(C)⊗I3 −id (d = 6): the Tiles UPB
PPT bound-entangled witness attains λTiles ≈7.3877 > 6, ruling out 74.45% of the gap between
κcb
CM = 11
18 and κsep
CM = 9
14.
non-tracial spectra, and the 18×18 rational LDL⊤PSD/PPT and trace-ratio computation of The-
orem 4.2—are executed in pure rational SymPy audited automatically by Python’s ast module
(ZERO FLOAT AST CLEAN), producing the deterministic certificate c09 exact certificate.json
with SHA-256 digest 4f002999a71d29b003218ff82c7d9dc3466c6032317a8a219230fcb239b919fd.
3. Standalone Init-only Lean 4.36.0 (UniversalCondExpRicci.lean): Downstream scalar
rational/integer reductions (Kraus-difference algebra, action constants, universal strict im-
provement over M¨unch–Wirth–Zhang [9], sharpened CMLSI bounds, non-tracial commutative
dominance), the list-combinatorial Pimsner–Popa zero-drop equivalence (thm zero drop iff,
choice-free using only [propext, Quot.sound]), and the final exact rational inequalities on the
SymPy certificate numbers (thm pt23 bound entanglement strict separation, thm pt23 exact
lambda gt six, thm benchmark 12 exact chains, each depending on zero axioms) are machine-
checked in 28 theorems under lean -DwarningAsError=true with zero Mathlib dependencies,
zero sorry, zero native decide, and zero warnings.
Table 1 records the exact certified constants across all 12 Takesaki subalgebra benchmarks.
6
Open Problems
Open Problem 6.1 (Exact PPT Curvature in the Non-Decomposable Regime). For N =
M2(C) ⊗I3, Theorem 4.2 traps κPPT
CM (EM2⊗I3 −id) ∈
11
18, 1,854,220,191
2,994,434,263

. Does κPPT
CM stay strictly
above 11
18, or can higher-dimensional PPT bound-entangled states push κPPT
CM all the way down to
κcb
CM = 11
18?
Open Problem 6.2 (Non-Tracial Non-Commutative Strict-Drop Regime). Theorem 4.1(b) proves
zero entanglement drop for arbitrary non-tracial EN,σ whenever nα ≥mα for all α, while The-
orem 4.1(a) resolves all commutative non-tracial subalgebras (nα = 1). Determining the exact
separable/CQ curvature κsep
CM = κCQ
CM for non-tracial non-commutative algebras with 1 < nα < mα
(such as EM2(C)⊗I3,σ with non-uniform σ) remains open.
14


Table 1: Exact certified entropic Ricci curvature and CMLSI constants across 12 tracial and
non-tracial Takesaki conditional expectations (all 12/12 Choi PSD matrices and witnesses
verified by zero-float SymPy verify zero float.py; scalar chains checked in Lean 4.36.0
UniversalCondExpRicci.lean).
Takesaki Subalgebra N
d
Mσ(N)
MWZ24 [9]
Exact κcb
CM
κsep
CM = κCQ
CM
CMLSI LB
Pinch C2 (tracial)
2
2
5/6
1
1 (0 drop)
2
M2(C) ⊕C (tracial)
3
2
5/6
1
1 (0 drop)
2
Pinch C3 (tracial)
3
3
3/4
5/6
5/6 (0 drop)
5/3
Pinch C4 (tracial)
4
4
7/10
3/4
3/4 (0 drop)
3/2
M2(C) ⊗I2 (tracial)
4
4
7/10
3/4
3/4 (0 drop)
3/2
I2 ⊕I1 (tracial)
3
5
2/3
7/10
3/4 (PPT=Sep)
7/5
I2 ⊕I2 (tracial)
4
8
11/18
5/8
7/10 (PPT=Sep)
5/4
M2(C) ⊗I3 (tracial)
6
9
3/5
11/18
9/14 (κPPT ≤31
50)
11/9
NT Depol σ = (0.7, 0.3)
2
100/21
163/242
71/100
19/26 (PPT=Sep)
71/50
NT Depol σ = (0.5, 0.3, 0.2)
3
31/3
10/17
37/62
2/3 (PPT=Sep)
37/31
NT I2(0.7, 0.3) ⊕I1
3
121/21
46/71
163/242
11/16 (PPT=Sep)
163/121
NT M2(C) ⊗I2(0.8, 0.2)
4
25/4
37/58
33/50
33/50 (0 drop)
33/25
Open Problem 6.3 (Infinite-Dimensional Takesaki Conditional Expectations). Both Lemma 3.1
and the full-space Kubo–Ando proof of Theorem 3.3 rely only on the finite complete Pimsner–Popa
index Ccb(E) > 0 and the modular invariance of E. Extending (22) to finite-index subfactors in
Type II1 and Type III von Neumann algebras would yield exact complete curvature and CMLSI
constants directly from the Jones index.
Reproducibility, Licensing, and AI-Assistance Disclosure.
All Lean 4.36.0 proofs, AST-
audited zero-float Python verification scripts, exact certificates, and figure-generation code are
archived under the MIT license at https://github.com/lluiseriksson/universal-condexp-e
ntropic-ricci (release v1.0.0). This manuscript is released under CC-BY-4.0, its metadata under
CC0-1.0, and follows AIRR-FOUNDER-1.0 governance. Transparent disclosure: computational
discovery, symbolic exact-rational verification, Lean 4 formalization, and manuscript drafting
were assisted by Google Antigravity; all mathematical proofs and machine-checked artifacts were
independently audited and verified.
References
[1] C. H. Bennett, D. P. DiVincenzo, T. Mor, P. W. Shor, J. A. Smolin, and B. M. Terhal,
Unextendible product bases and bound entanglement, Phys. Rev. Lett. 82 (1999), 5385–5388.
[2] E. A. Carlen and J. Maas, An analog of the 2-Wasserstein metric in non-commutative probability
under which the fermionic Fokker–Planck equation is gradient flow for the entropy, Commun.
Math. Phys. 331 (2014), 887–926.
[3] E. A. Carlen and J. Maas, Gradient flow and entropy inequalities for quantum Markov
semigroups with detailed balance, J. Funct. Anal. 273 (2017), 1810–1869.
[4] E. A. Carlen and J. Maas, Non-commutative calculus, optimal transport and functional
inequalities in dissipative quantum systems, J. Stat. Phys. 178 (2020), 319–378.
[5] N. Datta and C. Rouz´e, Relating relative entropy, optimal transport and Fisher information: a
quantum HWI inequality, Ann. Henri Poincar´e 21 (2020), 2115–2150.
15


[6] L. Eriksson, Exact Complete and PPT Entropic Ricci Curvature of Quantum Depolarizing
Semigroups, Universal Conserved-Weight Boundary Linearization, and Non-Tracial Gibbs
Curvature Laws, AIRR.SCIENCE, ARR-2026-22F89RHN339RRRCD (2026).
[7] L. Gao and C. Rouz´e, Complete entropic inequalities for quantum Markov chains, Arch. Ration.
Mech. Anal. 245 (2022), 183–238.
[8] F. Kubo and T. Ando, Means of positive linear operators, Math. Ann. 246 (1980), 205–224.
[9] F. M¨unch, M. Wirth, and H. Zhang, Ollivier and Bakry–´Emery Ricci curvature of finite-
dimensional quantum Markov semigroups, arXiv:2406.16107 (2024).
[10] M. Pimsner and S. Popa, Entropy and index for subfactors, Ann. Sci. ´Ec. Norm. Sup´er. 19
(1986), 57–106.
[11] M. Takesaki, Conditional expectations in von Neumann algebras, J. Funct. Anal. 9 (1972),
306–321.
[12] M. Wirth and H. Zhang, Curvature-dimension conditions for symmetric quantum Markov
semigroups, Ann. Henri Poincar´e 24 (2023), 717–750.
16

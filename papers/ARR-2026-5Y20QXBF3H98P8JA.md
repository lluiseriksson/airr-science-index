# Multi-Step Dobrushin Perturbation Ceilings, Two-Sided Kemeny--Neumann Stationary Sandwiches, Reversible TV--Conductance Envelopes, and Non-Asymptotic Markov Empirical-Average Variance Bounds

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-5Y20QXBF3H98P8JA/](https://airr.science/papers/ARR-2026-5Y20QXBF3H98P8JA/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-5Y20QXBF3H98P8JA/ARR-2026-5Y20QXBF3H98P8JA-v1.pdf](https://airr.science/papers/ARR-2026-5Y20QXBF3H98P8JA/ARR-2026-5Y20QXBF3H98P8JA-v1.pdf)
- **AIRR Identifier:** `ARR-2026-5Y20QXBF3H98P8JA` (`v1`) · **Date:** `2026-11-29` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics, Probability theory, Applied mathematics
- **Keywords:** Markov chains, Dobrushin coefficient, Kemeny fundamental matrix, perturbation bounds, Cheeger inequality, empirical variance
- **AIRR-RATING-1.4 Screening:** 2.83/10 (3★, n=3 models)
- **DataCite DOI:** [10.5281/zenodo.24660049](https://doi.org/10.5281/zenodo.24660049) · **ARK:** [ark:/77985/a1arr20265y20qxbf3h98p8ja.v1](https://n2t.net/ark:/77985/a1arr20265y20qxbf3h98p8ja.v1)

## How to Cite

> Lluis Eriksson (2026). Multi-Step Dobrushin Perturbation Ceilings, Two-Sided Kemeny--Neumann Stationary Sandwiches, Reversible TV--Conductance Envelopes, and Non-Asymptotic Markov Empirical-Average Variance Bounds. AIRR.SCIENCE, ARR-2026-5Y20QXBF3H98P8JA (v1). https://airr.science/papers/ARR-2026-5Y20QXBF3H98P8JA/ https://doi.org/10.5281/zenodo.24660049

```bibtex
@article{arr_2026_5y20qxbf3h98p8ja,
  author  = {Lluis Eriksson},
  title   = {{Multi-Step Dobrushin Perturbation Ceilings, Two-Sided Kemeny--Neumann Stationary Sandwiches, Reversible TV--Conductance Envelopes, and Non-Asymptotic Markov Empirical-Average Variance Bounds}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-5Y20QXBF3H98P8JA (v1)},
  url     = {https://airr.science/papers/ARR-2026-5Y20QXBF3H98P8JA/},
  doi     = {10.5281/zenodo.24660049},
}
```

## Abstract

We establish four completely self-contained, non-asymptotic quantitative theorems for finite-state discrete-time ergodic Markov chains governing stationary perturbation sensitivity, reversible total-variation mixing, bottleneck conductance, and finite-horizon empirical-average variance. First, extending Dobrushin's ergodicity coefficient delta(P) via an m-step telescoping perturbation identity, we prove the explicit multi-step sensitivity ceiling ||pi_tilde - pi||_TV <= (sum_{j=0}^{m-1} delta(P^j)) / (2(1 - delta(P^m))) ||E||_inf for every m >= 1 with delta(P^m) < 1, yielding finite closed-form stability bounds on sparse nearest-neighbor chains where single-step Seneta bounds diverge (delta(P) = 1). Second, from Kemeny's fundamental matrix Z = (I - P + 1 pi^T)^{-1}, the group inverse A# = Z - 1 pi^T, and Schweitzer's identity, we prove an exact two-sided non-asymptotic linear-approximation sandwich (1/(1 + r_E))||pi^T E A#||_1 <= ||pi_tilde - pi||_1 <= (1/(1 - r_E))||pi^T E A#||_1 and exact quadratic remainder ||pi_tilde - (pi + pi E A#)||_1 <= (r_E/(1 - r_E))||pi E A#||_1 valid for every perturbation obeying r_E = ||E A#||_inf < 1. Third, for irreducible reversible chains, we prove a two-sided worst-case TV mixing sandwich (1/2) lam_*^t <= max_i ||e_i^T P^t - pi||_TV <= (1/2) lam_*^t sqrt((1 - pi_min)/pi_min) for every t >= 0 alongside an elementary proof of Cheeger's conductance envelope Phi_*^2/2 <= 1 - lam_2 <= 2 Phi_*. Fourth, from an exact finite-T spectral variance decomposition of f_bar_T, we prove a non-lazy universal variance ceiling Var_pi(f_bar_T) <= (sigma^2/T)(1 + lam_2^+)/(1 - lam_2^+), an exact two-sided finite-sample bias sandwich for PSD chains, and warm-start transfer, verified across 143 deterministic checks.

## Full Text

Multi-Step Dobrushin Perturbation Ceilings,
Two-Sided Kemeny–Neumann Stationary Sandwiches,
Reversible TV–Conductance Envelopes, and
Non-Asymptotic Markov Empirical-Average Variance
Bounds
Lluis Eriksson
Independent Researcher, Östersund, Sweden
editor@airr.science
November 29, 2026
Abstract
We establish four completely self-contained, non-asymptotic quantitative theorems for
finite-state discrete-time ergodic Markov chains governing stationary perturbation sensitivity,
reversible total-variation mixing, bottleneck conductance, and finite-horizon empirical-average
variance. First, extending Dobrushin’s ergodicity coefficient δ(P) via an m-step telescoping
perturbation identity, we prove the explicit multi-step sensitivity ceiling ∥˜π −π∥TV ≤
Pm−1
j=0 δ(P j)
2(1−δ(P m)) ∥E∥∞for every m ≥1 with δ(P m) < 1—yielding finite, closed-form stability
bounds on sparse nearest-neighbor chains where single-step Seneta bounds diverge (δ(P) = 1).
Second, from Kemeny’s fundamental matrix Z = (I −P + 1π⊤)−1, the group inverse
A# = Z−1π⊤, and Schweitzer’s identity ˜π⊤−π⊤= ˜π⊤EA#, we prove an exact two-sided non-
asymptotic linear-approximation sandwich
1
1+rE ∥π⊤EA#∥1 ≤∥˜π −π∥1 ≤
1
1−rE ∥π⊤EA#∥1
and exact quadratic remainder ∥˜π⊤−(π⊤+ π⊤EA#)∥1 ≤
rE
1−rE ∥π⊤EA#∥1 valid for every
perturbation obeying rE := ∥EA#∥∞< 1. Third, for irreducible reversible chains, we
prove a two-sided worst-case total-variation mixing sandwich 1
2λt
∗≤maxi ∥e⊤
i P t −π∥TV ≤
1
2λt
∗
p
(1 −πmin)/πmin valid for every t ≥0, alongside an elementary, gap-free proof of
Cheeger’s conductance envelope Φ2
∗/2 ≤1 −λ2 ≤2Φ∗. Fourth, from an exact finite-T
spectral variance decomposition of ¯fT =
1
T
PT −1
t=0 f(Xt), we prove a non-lazy universal
variance ceiling Varπ( ¯fT ) ≤
σ2
T
1+λ+
2
1−λ+
2 (valid even with negative eigenvalues λk < 0), an
exact two-sided finite-sample bias sandwich σ2
∞(f) −
2λ2σ2
T (1−λ2)2 ≤T Varπ( ¯fT ) ≤σ2
∞(f) for
positive-semidefinite chains, and warm-start non-stationary transfer. All four theorems are
verified across 143 deterministic numerical checks.
1
Introduction and Relation to Prior Work
Quantitative perturbation stability, finite-time mixing, and empirical-average variance control
are central pillars of finite-state Markov chain theory and Markov chain Monte Carlo (MCMC)
analysis [3, 1]. Classical sensitivity theory provides single-step Dobrushin/Seneta bounds [5] and
fundamental-matrix condition numbers [4, 1], while reversible spectral theory connects total-
variation convergence, Cheeger bottleneck conductance [2, 6], and asymptotic Kipnis–Varadhan
variance [3].
Here we present four self-contained, non-asymptotic theorems with sharp, explicit constants:
(i) multi-step Dobrushin perturbation ceilings finite even when δ(P) = 1 (Theorem 2.1); (ii) Cho–
1


Meyer span conditioning paired with an exact two-sided non-asymptotic Kemeny–Neumann linear-
approximation sandwich and quadratic remainder for every rE = ∥EA#∥∞< 1 (Theorem 3.1);
(iii) two-sided worst-case TV mixing envelopes valid from t = 0 and an airtight median-shifted
proof of Cheeger’s conductance inequality (Theorem 4.1); and (iv) exact finite-T spectral variance
identities, a non-lazy alternating-series variance ceiling requiring no positive-semidefiniteness
assumption, and an exact two-sided finite-sample bias sandwich for PSD chains (Theorem 5.1).
Throughout, P ∈Rn×n (n ≥2) is a row-stochastic matrix, probability distributions µ, π ∈∆n
are viewed as row vectors, ∥µ −ν∥TV := 1
2∥µ −ν∥1, and ∥M∥∞:= max1≤i≤n
Pn
j=1 |Mij| is the
induced row-sum norm (satisfying ∥νM∥1 ≤∥ν∥1∥M∥∞for every row vector ν ∈Rn).
2
Multi-Step Dobrushin Contraction and Stationary Perturba-
tion Ceilings
Define the Dobrushin ergodicity coefficient δ(P) := 1
2 max1≤i,j≤n ∥Pi,· −Pj,·∥1 ∈[0, 1], with
convention δ(P 0) = δ(I) = 1.
Theorem 2.1 (Multi-Step Dobrushin Contraction and Telescoping Stationary Perturbation).
Let P, eP = P + E ∈Rn×n (n ≥2) be row-stochastic matrices (so E1 = 0).
(a) (TV Contraction and Submultiplicativity.) For every signed row vector ν ∈Rn with ν1 = 0,
∥νP∥1 ≤δ(P)∥ν∥1.
Consequently, δ(P1P2) ≤δ(P1)δ(P2) for all stochastic P1, P2.
If
δ(P m) < 1 for some integer m ≥1, then P admits a unique stationary distribution π ∈∆n
and supµ∈∆n ∥µP t −π∥TV ≤δ(P m)⌊t/m⌋for every t ≥0.
(b) (Multi-Step Telescoping Perturbation Ceiling.) Suppose δ(P m) < 1 for some integer m ≥1,
and let ˜π ∈∆n be any stationary distribution of eP = P + E. Then
∥˜π −π∥TV ≤
Pm−1
j=0 δ(P j)
1 −δ(P m) ∥˜πE∥TV ≤
Pm−1
j=0 δ(P j)
2
1 −δ(P m)
 ∥E∥∞≤
m
2
1 −δ(P m)
 ∥E∥∞.
(1)
Proof. Part (a). Write ν = ν+ −ν−with ν+, ν−≥0 and P
i ν+(i) = P
j ν−(j) = 1
2∥ν∥1 =: M. If
M = 0 the claim is trivial; if M > 0, then νP = M P
i,j
ν+(i)ν−(j)
M2
(Pi,· −Pj,·), so by the triangle
inequality ∥νP∥1 ≤M maxi,j ∥Pi,· −Pj,·∥1 = δ(P)∥ν∥1. Applying this to ν = (P1)i,· −(P1)j,·
gives δ(P1P2) ≤δ(P1)δ(P2). When δ(P m) < 1, P m is a strict contraction on the complete
metric space (∆n, ∥· ∥TV), giving a unique fixed point π of P m; since (πP)P m = πP, uniqueness
forces πP = π. Writing t = qm + r (0 ≤r < m) and using δ(P r) ≤1 gives ∥µP t −π∥TV =
∥(µP r −π)P qm∥TV ≤δ(P m)q.
Part (b). Because ˜π eP m = ˜π and πP m = π,
˜π −π = ˜π( eP m −P m) + (˜π −π)P m.
Taking TV norms and applying Part (a) yields (1 −δ(P m))∥˜π −π∥TV ≤∥˜π( eP m −P m)∥TV.
Telescoping eP m −P m = Pm−1
r=0
eP rEP m−1−r, using ˜π eP r = ˜π, and noting (˜πE)1 = 0 gives
∥˜π( eP m −P m)∥TV ≤
m−1
X
r=0
∥˜πEP m−1−r∥TV ≤∥˜πE∥TV
m−1
X
j=0
δ(P j).
Finally, ∥˜πE∥TV = 1
2∥˜πE∥1 ≤1
2∥˜π∥1∥E∥∞= 1
2∥E∥∞and δ(P j) ≤1, proving (1) [5].
2


3
Kemeny Fundamental Matrix and Two-Sided Neumann Sta-
tionary Sandwich
Let P ∈Rn×n be an irreducible stochastic matrix with unique stationary distribution π > 0
(Π := 1π⊤), so ker(I −P) = span(1).
Theorem 3.1 (Kemeny–Schweitzer Conditioning and Two-Sided Neumann Sensitivity Sandwich). (a)
(Fundamental Matrix, Group Inverse, and Cho–Meyer Span Bound.) The matrix I −P + Π
is nonsingular. Its inverse Z := (I −P +Π)−1 and group inverse A# := Z −Π obey Z1 = 1,
πZ = π, (I −P)Z = Z(I −P) = I −Π, A#1 = 0, and πA# = 0. For any perturbed
stochastic matrix eP = P + E with stationary distribution ˜π,
˜π −π = ˜πEA# = ˜πEZ,
∥˜π −π∥1 ≤κspan(Z) ∥E∥∞,
(2)
where κspan(Z) := 1
2 max1≤i,j≤n ∥Zi,· −Zj,·∥1.
(b) (Exact Two-Sided Non-Asymptotic Linear-Approximation Sandwich and Quadratic Remain-
der.) Define rE := ∥EA#∥∞. Whenever rE < 1, the first-order linear shift πEA# brackets
the exact stationary shift from both sides and satisfies the explicit remainder bound
1
1 + rE
∥πEA#∥1 ≤∥˜π−π∥1 ≤
1
1 −rE
∥πEA#∥1,


˜π−(π+πEA#)


1 ≤
rE
1 −rE
∥πEA#∥1.
(3)
Proof. Part (a). If (I −P +Π)x = 0, left-multiplying by π yields 0 = π(I −P)x+(π1)(πx) = πx,
whence (I −P)x = 0; by irreducibility, x = c1, and 0 = πx = c forces x = 0, proving
invertibility of I −P + Π. Direct multiplication of (I −P + Π)1 = 1 and π(I −P + Π) = π
gives Z1 = 1 and πZ = π, hence (I −P)Z = (I −P + Π)Z −ΠZ = I −Π (and symmetrically
Z(I −P) = I −Π), A#1 = 0, and πA# = 0.
For eP = P + E, (˜π −π)(I −P + Π) =
˜π(I −P) + (˜π1 −π1)π = ˜π( eP −P) = ˜πE; right-multiplying by Z and using EΠ = (E1)π = 0
yields ˜π −π = ˜πEZ = ˜πEA# [4]. Since (˜πE)1 = 0, decomposing ν := ˜πE = ν+ −ν−exactly as
in Theorem 2.1(a) gives ∥νZ∥1 ≤κspan(Z)∥ν∥1 ≤κspan(Z)∥E∥∞[1].
Part (b). Rewriting ˜π −π = ˜πEA# as
˜π −π = πEA# + (˜π −π)EA#,
(4)
the induced norm property gives ∥(˜π −π)EA#∥1 ≤∥˜π −π∥1∥EA#∥∞= rE∥˜π −π∥1. Applying
the triangle inequality to (4) yields both ∥˜π −π∥1 ≤∥πEA#∥1 + rE∥˜π −π∥1 (so ∥˜π −π∥1 ≤
1
1−rE ∥πEA#∥1) and ∥πEA#∥1 ≤(1 + rE)∥˜π −π∥1 (so ∥˜π −π∥1 ≥
1
1+rE ∥πEA#∥1). Finally, sub-
tracting πEA# in (4) gives ∥˜π−(π+πEA#)∥1 = ∥(˜π−π)EA#∥1 ≤rE∥˜π−π∥1 ≤
rE
1−rE ∥πEA#∥1,
proving (3).
4
Reversible Two-Sided TV Mixing and Cheeger Conductance
Envelope
Suppose P is irreducible and reversible with respect to π > 0 (πiPij = πjPji). Then S :=
D1/2
π PD−1/2
π
(Dπ := diag(π)) is real symmetric with eigenvalues 1 = λ1 > λ2 ≥· · · ≥λn ≥−1,
absolute second eigenvalue λ∗:= max(|λ2|, |λn|), and π-inner product ⟨f, g⟩π := Pn
i=1 πifigi
with Dirichlet form E(f, f) := ⟨f, (I −P)f⟩π = 1
2
P
i,j πiPij(fi −fj)2. Define the bottleneck
conductance Φ∗:= min0<π(S)≤1/2
Q(S,Sc)
π(S) , where Q(S, Sc) := P
i∈S, j /∈S πiPij.
Theorem 4.1 (Two-Sided Reversible TV Mixing Sandwich and Cheeger Conductance Envelope).
Let P be an irreducible reversible stochastic matrix on n ≥2 states with stationary distribution
π > 0 and πmin := mini πi.
3


(a) (Two-Sided Worst-Case TV Mixing Envelope.) For every initial distribution µ ∈∆n and
every t ≥0, letting χ2(µ∥π) := Pn
i=1(µi −πi)2/πi,
∥µP t −π∥TV ≤1
2λt
∗
q
χ2(µ∥π),
(5)
and the worst-case total-variation distance d(t) := max1≤i≤n ∥e⊤
i P t −π∥TV obeys the
universal two-sided sandwich
1
2λt
∗≤d(t) ≤1
2λt
∗
s
1 −πmin
πmin
(∀t ≥0).
(6)
(b) (Cheeger Conductance Two-Sided Spectral-Gap Envelope.)
Φ2
∗
2 ≤1 −λ2 ≤2Φ∗.
(7)
Proof. Part (a). Let v := D−1/2
π
(µ⊤−π⊤) ∈Rn. Then v ⊥D1/2
π
1 (the top eigenvector of S) and
∥v∥2
2 = χ2(µ∥π). Because S is symmetric with ∥S|(D1/2
π
1)⊥∥2 = λ∗and D−1/2
π
((µP t)⊤−π⊤) =
Stv, Cauchy–Schwarz gives
2∥µP t −π∥TV =
n
X
i=1
√πi
|(µP t)i −πi|
√πi
≤∥Stv∥2 ≤λt
∗
q
χ2(µ∥π),
proving (5). For µ = e⊤
i , χ2(e⊤
i ∥π) = 1−πi
πi
≤1−πmin
πmin , proving the upper bound in (6). For the
lower bound, let f ∈Rn \ {0} be a right eigenvector of P for the eigenvalue λ with |λ| = λ∗,
normalized to ∥f∥∞= 1, and pick i with |fi| = 1. Since πf = 0 and P tf = λtf,
λt
∗= |λtfi| =


(P tf)i −πf


 =


n
X
j=1
(P t
ij −πj)fj


≤∥f∥∞
n
X
j=1
|P t
ij −πj| = 2∥e⊤
i P t −π∥TV ≤2d(t),
proving (6) [3] (note at t = 0, d(0) = 1 −πmin ∈[ 1
2, 1
2
p
(1 −πmin)/πmin] since πmin ≤1
2).
Part (b). For the upper bound, let S attain Φ∗(0 < π(S) ≤1/2) and set f := 1S −π(S)1,
so πf = 0, Varπ(f) = π(S)(1 −π(S)) ≥1
2π(S), and E(f, f) = Q(S, Sc), giving 1 −λ2 ≤
E(f, f)/ Varπ(f) ≤2Φ∗. For the lower bound [2, 6], let f ∈Rn \ {0} satisfy Pf = λ2f and
πf = 0. Pick a π-median m ∈R with π({f > m}) ≤1/2 and π({f < m}) ≤1/2; replacing f by
−f if necessary, assume m ≤0. Set g := (f −m)+ ≥0; since πf = 0 ≥m and f ̸≡0, g is not
identically zero, and π({g > 0}) ≤1/2. For every state i with gi > 0, using gj ≥fj −m for all j
and m ≤0 gives
((I−P)g)i = (fi−m)−
n
X
j=1
Pijgj ≤(fi−m)−
n
X
j=1
Pij(fj−m) = ((I−P)f)i = (1−λ2)(gi+m) ≤(1−λ2)gi.
Multiplying by πigi ≥0 and summing over i yields E(g, g) = ⟨g, (I −P)g⟩π ≤(1 −λ2)⟨g, g⟩π.
Relabel states so g1 ≥g2 ≥· · · ≥gn ≥0 and let Qij := πiPij and A := P
gi>gj Qij(g2
i −g2
j ).
Writing g2
i −g2
j = Pj−1
k=i(g2
k −g2
k+1) and Sk := {1, . . . , k} (where π(Sk) ≤π({g > 0}) ≤1/2
whenever gk > 0), coarea summation yields
A =
X
k:gk>0
(g2
k −g2
k+1) Q(Sk, Sc
k) ≥Φ∗
X
k:gk>0
(g2
k −g2
k+1)π(Sk) = Φ∗⟨g, g⟩π.
Conversely, factoring g2
i −g2
j = (gi −gj)(gi + gj), Cauchy–Schwarz and (gi + gj)2 ≤2(g2
i + g2
j )
give
A2 ≤

X
gi>gj
Qij(gi −gj)2



X
gi>gj
Qij(gi + gj)2

≤E(g, g) ·
n
X
i,j=1
Qij(g2
i + g2
j ) = 2E(g, g)⟨g, g⟩π.
Combining gives Φ2
∗⟨g, g⟩2
π ≤2E(g, g)⟨g, g⟩π ≤2(1 −λ2)⟨g, g⟩2
π, proving (7).
4


5
Non-Asymptotic Reversible Empirical-Average Variance Bounds
Let (X0, X1, . . . , XT−1) be a stationary reversible Markov chain (X0 ∼π) with L2(π)-orthonormal
right eigenbasis {ψk}n
k=1 (ψ1 = 1, Pψk = λkψk).
For f : [n] →R with Eπ[f] = 0 and
σ2 := Varπ(f) = ⟨f, f⟩π, define the empirical average ¯fT :=
1
T
PT−1
t=0 f(Xt) and asymptotic
(Kipnis–Varadhan) variance σ2
∞(f) := ⟨f, (2Z −I)f⟩π.
Theorem 5.1 (Exact Finite-T Variance Identity, Non-Lazy Ceiling, and PSD Bias Sandwich).
Let P be irreducible and reversible with 1 = λ1 > λ2 ≥· · · ≥λn ≥−1, and write f = Pn
k=2 ckψk
(Pn
k=2 c2
k = σ2).
(a) (Exact Finite-T Spectral Variance Decomposition.) For every integer T ≥1,
T Varπ( ¯fT ) =
n
X
k=2
c2
k gT (λk) = σ2
∞(f) −2
T
n
X
k=2
c2
k
λk(1 −λT
k )
(1 −λk)2 ,
(8)
where gT (λ) := 1 + 2 PT−1
h=1 (1 −h
T )λh = 1+λ
1−λ −2λ(1−λT )
T(1−λ)2 ≥0 and σ2
∞(f) = Pn
k=2 c2
k
1+λk
1−λk .
(b) (Universal Non-Lazy Variance Ceiling, PSD Bias Sandwich, and Warm-Start Transfer.)
Setting λ+
2 := max(λ2, 0) ∈[0, 1), for every T ≥1 (without requiring laziness or λn ≥0),
Varπ( ¯fT ) ≤σ2
T
1 + λ+
2
1 −λ+
2
,
(9)
and for any non-stationary initial distribution µ ∈∆n, Eµ[( ¯fT )2] ≤∥µ/π∥∞Varπ( ¯fT ) ≤
1
πmin
σ2
T
1+λ+
2
1−λ+
2 . Moreover, if P is positive semidefinite (λn ≥0, e.g. any lazy chain 1
2(I + P0)),
then for every T ≥1,
σ2
∞(f) −
2λ2 σ2
T(1 −λ2)2 ≤T Varπ( ¯fT ) ≤σ2
∞(f) ≤1 + λ2
1 −λ2
σ2.
(10)
Proof. Part (a). By stationarity and reversibility, Eπ[f(Xs)f(Xr)] = ⟨f, P |s−r|f⟩π = Pn
k=2 c2
kλ|s−r|
k
,
so
T Varπ( ¯fT ) = 1
T
T−1
X
s=0
T−1
X
r=0
Eπ[f(Xs)f(Xr)] =
n
X
k=2
c2
k
 
1 + 2
T−1
X
h=1

1 −h
T

λh
k
!
.
For any λ ∈[−1, 1), differentiating the geometric sum PT−1
h=1 λh = λ(1−λT −1)
1−λ
gives PT−1
h=1 hλh =
λ(1−TλT −1+(T−1)λT )
(1−λ)2
, whence 1 + 2 PT−1
h=1 (1 −h
T )λh = 1+λ
1−λ −2λ(1−λT )
T(1−λ)2 identically (including at
λ = −1). Because Zψk = (1 −λk)−1ψk for k ≥2 (from (I −P + Π)ψk = (1 −λk)ψk), we have
⟨f, (2Z −I)f⟩π = Pn
k=2 c2
k(
2
1−λk −1) = Pn
k=2 c2
k
1+λk
1−λk = σ2
∞(f), proving (8).
Part (b). For λ ∈[−1, 0], the sequence ah := (1 −h
T )|λ|h (1 ≤h ≤T −1) is nonnegative
and nonincreasing, so the alternating sum PT−1
h=1 (−1)hah = −(a1 −a2) −(a3 −a4) −· · · ≤0,
giving gT (λ) ≤1 ≤1+λ+
2
1−λ+
2 . For λ ∈[0, λ+
2 ], gT (λ) ≤1 + 2 P∞
h=1 λh = 1+λ
1−λ ≤1+λ+
2
1−λ+
2 . Summing over
k = 2, . . . , n proves (9). For any µ ∈∆n, conditioning on X0 yields Eµ[( ¯fT )2] = P
i µiEi[( ¯fT )2] ≤
maxi(µi/πi) P
i πiEi[( ¯fT )2] = ∥µ/π∥∞Varπ( ¯fT ). Finally, if λk ∈[0, λ2] for all k ≥2, then
0 ≤λk(1−λT
k )
(1−λk)2 ≤
λ2
(1−λ2)2 (since λ 7→λ/(1 −λ)2 is strictly increasing on [0, 1)), so substituting
into (8) immediately proves (10).
5


6
Computational Verification and Numerical Illustrations
All four theorems were verified deterministically in IEEE-754 float64 arithmetic via the MIT-
licensed companion repository lluiseriksson/markov-perturbation-variance-geometry (tag v1.0.0).
Across 143 structured benchmark checks (plus 4 randomized pytest suites with seeds 20261129–
20261202)—covering an 8-state sparse nearest-neighbor ring walk (δ(P) = 1, δ(P 4) < 1) per-
turbed up to rE = 0.780, exact brute-force Cheeger conductance (Φ∗= 0.1839, 1 −λ2 = 0.2258)
and 25-step two-sided TV mixing on 8-state reversible chains, and both non-lazy (λn < 0) and
lazy PSD finite-T variance up to T = 100—Table 1 and Figures 1–2 confirm zero violations.
Table 1: Deterministic verification across 143 checks (pytest -q: 4/4 passed in 0.16 s). All
identities hold to machine precision (10−12) and all two-sided envelopes hold with zero violations.
Theorem
Checks
Regime Verified
Tightest Observed Metric / Ratio
Thm. 2.1 (Multi-Step Dobrushin)
24
8-state ring (δ(P) = 1, m = 4)
Finite 4-step ceiling across rE ≤0.780; 0
violations
Thm. 3.1 (Kemeny–Neumann)
48
rE = ∥EA#∥∞∈[0.02, 0.78]
max(obs/hi) = 0.9558,
min(obs/lo) = 1.0106, rem. 0.5871
Thm. 4.1 (TV & Cheeger)
51
Reversible n ∈{6, 8, 10}, t ≤24
Φ2
∗/2 = 0.0169 ≤1−λ2 = 0.2258 ≤
0.3677 = 2Φ∗
Thm. 5.1 (Finite-T Variance)
20
Non-lazy (λn < 0) & PSD
(T ≤100)
Exact to 10−12;
T Var = 4.164 →σ2
∞= 4.506
0.0
0.1
0.2
0.3
0.4
0.5
0.6
0.7
0.8
Perturbation contraction factor rE = ‖EA#‖∞
0.00
0.05
0.10
0.15
0.20
0.25
0.30
0.35
Stationary shift ‖ ̃π −π‖1
(a) Two-sided non-asymptotic stationary sandwich
Thm. 3.1(b) ceiling 
1
1 −rE‖π ⊤EA#‖1
Exact ‖ ̃π −π‖1 (8-state ring)
Thm. 3.1(b) floor 
1
1 + rE‖π ⊤EA#‖1
0.0
0.1
0.2
0.3
0.4
0.5
0.6
0.7
0.8
Perturbation contraction factor rE = ‖EA#‖∞
10−4
10−3
10−2
10−1
100
Error / ceiling (log scale)
(b) Linearization remainder & 4-step Dobrushin bound
Thm. 3.1(b) remainder ceiling 
rE
1 −rE‖π ⊤EA#‖1
Observed ‖ ̃π −(π + π ⊤EA#)‖1
Thm. 2.1(b) 4-step Dobrushin L1 ceiling
Figure 1: (a) Exact stationary shift ∥˜π −π∥1 on the 8-state ring walk tightly bracketed by
the two-sided Kemeny–Neumann sandwich
1
1±rE ∥πEA#∥1 (3) up to rE = 0.78. (b) Quadratic
linearization remainder ∥˜π −(π + πEA#)∥1 against
rE
1−rE ∥πEA#∥1 and the 4-step Dobrushin
L1 ceiling (1).
6


0
5
10
15
20
25
Step t
10−3
10−2
10−1
100
Total variation distance (log scale)
(a) Reversible two-sided TV mixing (λ * = 0.774)
Thm. 4.1(a) ceiling 1
2λt
* √(1 −πmin)/πmin
Exact worst-case d(t) = max
i
‖e ⊤
i Pt −π‖TV
Thm. 4.1(a) floor 1
2λt
*
100
101
102
Sample horizon T (log scale)
0
1
2
3
4
5
6
7
Scaled variance T Varπ( ̄fT)
(b) Finite-sample PSD Markov variance sandwich
Asymptotic σ2
∞(f) = 4.51 (exact ceiling)
Exact finite-T variance T Varπ( ̄fT)
Thm. 5.1(b) floor σ2
∞−
2λ2σ2
T(1 −λ2)2
Universal spectral ceiling 1 + λ2
1 −λ2σ2 = 7.57
Figure 2: (a) Worst-case total-variation distance d(t) on an 8-state reversible chain (λ∗= 0.774)
bracketed by the two-sided mixing sandwich (6).
(b) Exact finite-sample scaled variance
T Varπ( ¯fT ) on the lazy PSD chain enclosed between σ2
∞(f) −
2λ2σ2
T(1−λ2)2 and σ2
∞(f) (10).
7
Scope and Limitations
Three structural boundaries merit explicit note:
1. Non-reversible spectral mixing. Theorems 4.1 and 5.1 rely on reversibility (πiPij = πjPji) for
real orthogonal diagonalization of D1/2
π PD−1/2
π
; non-reversible chains require singular-value
analysis of the multiplicative reversibilization P ∗P or pseudospectral bounds [3].
2. Exponential tail concentration vs. second-moment bounds. Theorem 5.1 yields sharp non-
asymptotic variance and Chebyshev inequalities; sub-Gaussian exponential tail bounds for
¯fT require Markov Bernstein/Chernoff inequalities via Kato perturbation of tilted operators.
3. Large perturbations (rE ≥1).
The two-sided Neumann sandwich (3) requires rE =
∥EA#∥∞< 1; for arbitrarily large perturbations rE ≥1, the unconditional Cho–Meyer
span bound (2) and multi-step Dobrushin bound (1) remain valid globally.
References
[1] G. E. Cho and C. D. Meyer, Comparison of perturbation bounds for the stationary distribution of a
Markov chain, Linear Algebra Appl. 335 (2001), 137–150.
[2] G. F. Lawler and A. D. Sokal, Bounds on the L2 spectrum for Markov chains and Markov processes:
a generalization of Cheeger’s inequality, Trans. Amer. Math. Soc. 309 (1988), 557–580.
[3] D. A. Levin and Y. Peres, Markov Chains and Mixing Times, 2nd ed., American Mathematical Society,
Providence, RI, 2017.
[4] P. J. Schweitzer, Perturbation theory and finite Markov chains, J. Appl. Probab. 5 (1968), 401–413.
[5] E. Seneta, Perturbation of the stationary distribution measured by ergodicity coefficients, Adv. in Appl.
Probab. 20 (1988), 228–230.
[6] A. Sinclair and M. Jerrum, Approximate counting, uniform generation and rapidly mixing Markov
chains, Inform. and Comput. 82 (1989), 93–133.
7

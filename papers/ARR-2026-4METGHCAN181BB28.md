# The Full-Space Bosonic and Fermionic Gurvits-Barnum Theorems: Exact Inscribed PPT Balls in D(Sym^2(C^d)) via a Universal Cubic Law, and Universal Antiunitary Concurrence Balls Yielding R_sep(D(Lambda^2(C^4))) = 1/(2 sqrt(3))

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-4METGHCAN181BB28/](https://airr.science/papers/ARR-2026-4METGHCAN181BB28/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-4METGHCAN181BB28/ARR-2026-4METGHCAN181BB28-v1.pdf](https://airr.science/papers/ARR-2026-4METGHCAN181BB28/ARR-2026-4METGHCAN181BB28-v1.pdf)
- **AIRR Identifier:** `ARR-2026-4METGHCAN181BB28` (`v1`) · **Date:** `2026-12-10` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics, Quantum Information, Linear Algebra, Matrix Analysis
- **Keywords:** bosonic entanglement, fermionic entanglement, Gurvits-Barnum theorem, inscribed PPT ball, Slater separability, Sym^2(C^d), Lambda^2(C^4), universal cubic law, Uhlmann antiunitary concurrence, singular value inequality, Hodge star dualizer, Lean 4
- **AIRR-RATING-1.4 Screening:** 6.63/10 (7★, n=3 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20264metghcan181bb28.v1](https://n2t.net/ark:/77985/a1arr20264metghcan181bb28.v1)

## How to Cite

> Lluis Eriksson (2026). The Full-Space Bosonic and Fermionic Gurvits-Barnum Theorems: Exact Inscribed PPT Balls in D(Sym^2(C^d)) via a Universal Cubic Law, and Universal Antiunitary Concurrence Balls Yielding R_sep(D(Lambda^2(C^4))) = 1/(2 sqrt(3)). AIRR.SCIENCE, ARR-2026-4METGHCAN181BB28 (v1). https://airr.science/papers/ARR-2026-4METGHCAN181BB28/

```bibtex
@article{arr_2026_4metghcan181bb28,
  author  = {Lluis Eriksson},
  title   = {{The Full-Space Bosonic and Fermionic Gurvits-Barnum Theorems: Exact Inscribed PPT Balls in D(Sym^2(C^d)) via a Universal Cubic Law, and Universal Antiunitary Concurrence Balls Yielding R_sep(D(Lambda^2(C^4))) = 1/(2 sqrt(3))}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-4METGHCAN181BB28 (v1)},
  url     = {https://airr.science/papers/ARR-2026-4METGHCAN181BB28/},
}
```

## Abstract

We resolve two foundational open problems in the geometry of identical-particle quantum entanglement around maximally mixed states by establishing completely self-contained, computer-free exact Hilbert-Schmidt ball theorems for both two-particle bosons and four-mode fermions. First, lifting the uniform-marginal restriction Tr_2(rho) = (1/d) I_d to the full bipartite bosonic state space D(Sym^2(C^d)) for every local dimension d >= 2, we prove trace-general Sym^2(C^d) contraction identities and introduce the convex quadratic substitution y = (1 + tau^2 x)^(-1) forcing global maximization over arbitrary complex matrices Z in C^{d x d} onto Hermitian Z. Eliminating three-value critical spectra via Vieta sum zero and Newton-identity circle rotations yields the exact full-space bosonic PPT ball radius R_full(d) governed by the unique negative root u_*(d) in (-1/(d-1), 0) of the universal cubic (d(d-1)/2) u^3 + d u^2 + d u + 1 = 0, coinciding with R_u(2) = 1/(2 sqrt(6)) at d = 2 and strictly shrinking for all d >= 3 with explicit constructive dominance R_full^(-2)(d) - R_u^(-2)(d) > d(d+1)^2(d-2)^2/((d-1)(d+2)) > 0 and strictly positive diagonal boundary witnesses rho_*. Second, we prove a six-line tail singular-value inequality sum_{i=2}^N sigma_i(Lambda U Lambda) >= sum_{j=1}^{N-1} r_{j+1} r_{N+1-j} for all U in U(N) and all N >= 2, yielding exact all-N unitary maximization of Uhlmann antiunitary concurrence max_{V in U(N)} C_Theta(V rho V^dag) = max(0, lambda_1 - sum_{j=1}^{N-1} sqrt(lambda_{j+1} lambda_{N+1-j})) and exact zero-concurrence purity thresholds p_2^*(2k) = 2/(N+2) and p_2^*(2k+1) = 6/(3N+7) for all N >= 3 with explicit rank-(ceil(N/2)+1) boundary states rho_*^(N) and exact PSD-inradius separation for N >= 5. Constructing the explicit unitary congruence U^T D_4 U = I_6 on Lambda^2(C^4) establishes the exact fermionic Gurvits-Barnum separability ball R_sep(D(Lambda^2(C^4))) = 1/(2 sqrt(3)) (purity p_2 <= 1/4), proving that distinguishable two-qubit states (N=4) and four-mode fermions (N=6) uniquely tie as the global maximum across all N >= 3. Backed by 16 AST-pure exact-Q/Z checks, 36 zero-import constructive Lean 4.36.0 theorems (0 sorryAx, 0 Classical.choice), and 29/29 adversarial pytest.

## Full Text

AIRR.SCIENCE · ARR-2026-4METGHCAN181BB28 v1 [Mathematics] 10 Dec 2026

The Full-Space Bosonic and Fermionic Gurvits–Barnum
Theorems: Exact Inscribed PPT Balls in D(Sym2(Cd)) via
a Universal Cubic Law, and Universal Antiunitary
Concurrence Balls Yielding Rsep(D(Λ2(C4))) = 2√1 3
Lluis Eriksson
December 10, 2026
Abstract
We establish the exact Hilbert–Schmidt PPT balls around the maximally mixed state for
bosons on the full symmetric space D(Sym2 (Cd )) (d ≥ 2) and the exact separable state-space
ball for fermions on the antisymmetric four-mode space D(Λ2 (C4 )) through two completely
analytic, computer-free structural theorems. First, lifting the uniform-marginal restriction of [1],
we determine the exact radius of the largest positive-partial-transpose (PPT) ball inscribed in the
2
full bosonic state space D(Sym2 (Cd )) centered at ρiso = d(d+1)
PSym2 for every local dimension
d ≥ 2. We prove that the partial-transpose projection XS = PSym2 ((|ψ⟩⟨ψ|)T2 )PSym2 satisfies the
trace-general identities Tr(XS ) = 12 (∥Z∥2F +| Tr Z|2 ) and ∥XS ∥2F = 14 (∥Z∥4F +2∥Z 2 ∥2F +| Tr(Z 2 )|2 )
for every Z ∈ Cd×d (with arbitrary Tr Z), and that the substitution y = (1 + τ 2 x)−1 converts the
Cartesian-split envelope into a strictly convex quadratic in y, forcing global maximization onto
Hermitian matrices. Combining Newton’s three-variable circle invariance with a two-line (p, q)split elimination shows that the exact full-space radius Rfull (d) is governed for all d ≥ 2 by the
unique negative root u∗ (d) ∈ [−1, 0) of the universal cubic d(d−1)
u3 +du2 +du+1 = 0, giving exact
2
1
coincidence Rfull (2) = Ru (2) = 2√6 at d = 2, the explicit Cardano radical u∗ (3) = −(1 + 21/3 )−1
(Rfull (3) ≈ 0.09809 < Ru (3) ≈ 0.10143) at d = 3, and three-line constructive sharpness via strictly
positive diagonal boundary states ρ∗ for every d ≥ 2. Second, for any N ≥ 2, Λ = diag(r1 , . . . , rN )
(r1 ≥ · · · ≥ rN ≥ 0), and arbitrary unitary U ∈ U(N ), we prove the six-line tail singular-value
PN
PN −1
inequality i=2 σi (ΛU Λ) ≥ j=1 rj+1 rN +1−j , yielding the exact all-N unitary maximum of

PN −1 p
Uhlmann’s antiunitary concurrence maxV ∈U(N ) CΘ (V ρV † ) = max 0, λ1 − j=1
λj+1 λN +1−j .
From this we prove by hand for every N ≥ 3 the exact zero-concurrence purity threshold and
state-space Hilbert–Schmidt ball radius

 2
N −2



(N even),
(N even),


N
(N + 2)
N +2
2
p∗2 (N ) =
RΘ
(N ) =
3N − 7


 6


(N odd),
(N odd),
N (3N + 7)
3N + 7
1
simultaneously unifying two bosonic qubits (N = 3: Rsep = 2√
), two distinguishable qubits (N =
6
1
1
4: Rsep = 2√3 , Gurvits–Barnum), and two fermions in four modes D(Λ2 (C4 )) (N = 6: Rsep = 2√
,
3
1
1
2
2
2
4
p2 ≤ 4 ), revealing the unique global peak coincidence Rsep (C ⊗ C ) = Rsep (Λ (C )) = 2√3 . The
core algebraic identities, universal cubic bounds, three-branch boundary positivity, odd-N quartic
identity, finite even-N purity identities (N ∈ {4, 6, 8}), and global peak theorem are independently
verified across 16 AST-pure exact-Q/Z checks, 36 zero-import constructive Lean 4.36.0 theorems
(0 sorryAx, 0 Classical.choice), and 29 adversarial pytest tests.

1

Introduction

Determining the exact size of the largest entanglement-free or positive-partial-transpose (PPT) [2, 3]
Hilbert–Schmidt ball around the maximally mixed state is a cornerstone of quantum information
1


geometry [4, 5]. For two distinguishable qudits on Cd ⊗ Cd , Gurvits and Barnum [6, 7] proved that
the largest inscribed separable ball around d12 Id2 has exact radius RGB (d) = d√d12 −1 , which for two

1
qubits (d = 2) matches the purity threshold Tr(ρ2 ) ≤ 13 (RGB (2) = 2√
) obtained from Wootters’
3
concurrence [8] and Verstraete–Audenaert–De Moor’s unitary maximization [9].
For indistinguishable two-particle quantum systems—bosons on Sym2 (Cd ) and fermions on
2
Λ (Cd ) [10, 11]—two fundamental open questions remained:

1. Full-Space Bosonic
PPT Ball: Recently [1] determined the exact inscribed PPT ball
r

(d−1)(d+2)
on the uniform-marginal bosonic slice Du (Sym2 (Cd )) = {ρ ∈
d5 (d+1)
D(Sym2 (Cd )) : Tr2 (ρ) = d1 Id }, leaving open what happens in the full bosonic state space
D(Sym2 (Cd )) once su(d) single-particle marginal perturbations are permitted (Open Prob-

radius Ru (d) =

lem 6.1 of [1]).

2. Exact Fermionic Separable Ball and Universal Antiunitary Concurrence: For two
fermions in four single-particle modes (Λ2 (C4 ), dim = 6), Schliemann, Cirac, Kuś, Lewenstein,
and Loss [10] showed that a mixed state ρ ∈ D(Λ2 (C4 )) is fermionic-separable (a convex mixture
P
of Slater determinants) if and only if its fermionic concurrence CF (ρ) = max(0, σ1 − 6i=2 σi )
vanishes, where σi are the square roots of the eigenvalues of ρD4 ρ∗ D4 and D4 is the Hodge-star
conjugation involution. This is a prime instance of Uhlmann’s general antiunitary concurrence
CΘ (ρ) [12, 13] on CN (N = 3 for two bosonic qubits, N = 4 for two distinguishable qubits,
N = 6 for two fermions in four modes). Yet the exact maximal zero-concurrence state-space ball
radius RΘ (N ) (equivalently the critical purity threshold p∗2 (N )) for N ≥ 5—and in particular
the exact fermionic separability radius Rsep (D(Λ2 (C4 )))—had not been determined.
In this work we solve both problems completely and purely analytically across all dimensions:
• Section 2 (Full-Space Bosonic Gurvits–Barnum Theorem): We prove that allowing
arbitrary su(d) marginal perturbations leaves the radius unchanged at d = 2 (Rfull (2) =
1
Ru (2) = 2√
) but strictly shrinks it for every d ≥ 3, governed by the unique negative root
6
u∗ (d) ∈ [−1, 0) of the universal cubic d(d−1)
u3 + du2 + du + 1 = 0 (Theorem 2.2), with explicit
2
diagonal boundary states ρ∗ proved strictly positive in three lines.
• Section 3 (Six-Line Tail Singular-Value Law & Universal Antiunitary Concurrence
P
PN −1
Balls): We prove an elementary six-line matrix inequality N
i=2 σi (ΛU Λ) ≥
j=1 rj+1 rN +1−j
for all U ∈ U(N ) (Theorem 3.1), yielding the exact all-N unitary maximum of CΘ (Corollary 3.2)
and the exact universal purity and Hilbert–Schmidt balls p∗2 (2k) = N 2+2 and p∗2 (2k + 1) =
6
3N +7 (Theorem 3.4). Specializing to N ∈ {3, 4, 6} gives the exact fermionic separable ball
1
Rsep (D(Λ2 (C4 ))) = 2√
(p2 ≤ 14 ), matching two distinguishable qubits at the unique global
3
maximum across all N ≥ 3 (Corollary 3.6).

2

Exact Inscribed PPT Balls in Full D(Sym2 (Cd )) via a Universal
Cubic Law

Let PSym2 = 12 (Id2 + F ) denote the orthogonal projector onto Sym2 (Cd ) ⊂ Cd ⊗ Cd (DS :=
dim Sym2 (Cd ) = d(d+1)
, F |ab⟩ = |ba⟩), and let ρiso = D1S PSym2 be the maximally mixed bosonic
2
state. Any ρ ∈ D(Sym2 (Cd )) decomposes orthogonally as ρ = ρiso + ∆, where ∆ ∈ Herm0 (Sym2 (Cd ))
has Tr(∆) = 0 (now including both su(d) marginal perturbations and traceless uniform-marginal
correlations Vd := {H ∈ Herm(Sym2 (Cd )) : Tr2 (H) = 0}) and ∥∆∥F = ∥ρ − ρiso ∥F .
P
For any unit vector |ψ⟩ = da,b=1 Zab |ab⟩ ∈ Cd ⊗ Cd (∥Z∥F = 1, with arbitrary trace Tr Z ∈ C),
write X = (|ψ⟩⟨ψ|)T2 (Xab,cd = Zad Zcb ), XS = PSym2 XPSym2 , and its traceless part X0 = XS −
Tr(XS )
2
d
DS PSym2 ∈ Herm0 (Sym (C )).

2


Theorem 2.1 (Trace-General Sym2 (Cd ) Identities and Convex Cartesian Reduction). For every
integer d ≥ 2 and every nonzero matrix Z ∈ Cd×d (normal or non-normal, arbitrary Tr Z),

1
∥Z∥2F + | Tr Z|2 ,
2

1
=
∥Z∥4F + 2∥Z 2 ∥2F + | Tr(Z 2 )|2 .
4

Tr(XS ) =

(1)

∥XS ∥2F

(2)

4∥X ∥2

S F
Consequently, defining the scale-invariant functional Jd (Z) := (2 Tr X
2 =
S)

sup

Z∈Cd×d \{0}

Jd (Z) =

2 2 + 2 Pd λ4
i=1 λi
i=1 i
 .
Pd
Pd
2
2 2
i=1 λi + ( i=1 λi )

2

sup

∥Z∥4F +2∥Z 2 ∥2F +| Tr(Z 2 )|2
,
(∥Z∥2F +| Tr Z|2 )2

λ∈Rd \{0}

Pd


(3)

Proof. Since (|ψ⟩⟨ψ|)ab,cd = Zab Zcd , partial transposition on the second register gives Xab,cd = Zad Zcb .
Direct index contraction yields:
• Tr(X) = a,b Xab,ab = a,b |Zab |2 = ∥Z∥2F and Tr(F X) = a,b Xba,ab =
| Tr Z|2 , so Tr(XS ) = 12 (Tr(X) + Tr(F X)) = 21 (∥Z∥2F + | Tr Z|2 ), proving (1).
P

P

P

P

a,b Zbb Zaa

=

• Expanding XS = 14 (X + F X + XF + F XF ) and using F 2 = Id2 and trace cyclicity yields
16∥XS ∥2F = 4 Tr(X 2 ) + 8 Tr(X 2 F ) + 4 Tr(XF XF ). Direct index contraction gives:
Tr(X 2 ) =

X

Zae Zcb Zcb Zae = ∥Z∥4F ,

a,b,c,e

Tr(X F ) =
2

X

Zae Zcb Zca Zbe =

Tr(XF XF ) =

(ZZ † )ab (Z † Z)ba = Tr(ZZ † Z † Z) = ∥Z 2 ∥2F ,

a,b

a,b,c,e

X

X

Zae Zcb Zea Zbc =

X

2

Zae Zea

= | Tr(Z 2 )|2 ,

a,e

a,b,c,e

with no explicit | Tr Z|2 term, proving (2) for arbitrary Tr Z.
Now normalize ∥Z∥F = 1 and multiply Z by a phase eiθ (leaving Jd (Z) invariant) so that Tr Z = t ≥ 0
is real. Write the Cartesian split Z = A + iK with A = 12 (Z + Z † ) ∈ Herm(Cd ) (Tr A = t) and K =
1
†
d
2
2
2
2
2
2i (Z−Z ) ∈ Herm0 (C ) (Tr K = 0), satisfying ∥A∥F +∥K∥F = 1. Since Z = (A −K )+i(AK+KA)
†
is orthogonal in the real Hilbert–Schmidt inner product Re Tr(X Y ), the cross terms ∓2 Tr(A2 K 2 )
cancel identically regardless of Tr A:
∥Z 2 ∥2F = Tr(A4 ) + Tr(K 4 ) + 2 Tr (AK)2


≤

q

Tr(A4 ) +

q

2

Tr(K 4 ) ,

using Tr((AK)2 ) ≤ Tr(A2 K 2 ) ≤ Tr(A4 ) Tr(K 4 ) by Cauchy–Schwarz. We also note the selfcontained sharp traceless quartic bound Tr(K 4 ) ≤ cd ∥K∥4F for all K ∈ Herm0 (Cd ) with cd =
Pd
P
P 2
d2 −3d+3
4
µi = 0,
µi = 1} gives the cubic Lagrange condition
i=1 µi on {
d(d−1) [1]: maximizing
3
4µi − 2αµi − β = 0, so any three-value maximizer has α1 + α2 + α3 = 0 and (for d ≥ 4) rotates along
the constant-quartic Newton circle {x + y + z = 0, x2 + y 2 + z 2 = const} to four distinct values, a
P
contradiction (while for d = 3, µ4i = 12 = c3 identically); among traceless two-value (p, q)-splits
P 4
p3 +q 3
d
3
d2 −3d+3
(p + q = d),
µi = pq(p+q)
2 = pq − d is maximized at p = 1, q = d − 1, yielding cd =
d(d−1) .
2
2
Moreover, | Tr(Z )| ≤ ∥Z∥F = 1 unconditionally by Cauchy–Schwarz. If A = 0, then t = 0 and
Jd (Z) ≤ 2 + 2cd , which is already attained by a real traceless diagonal matrix (K q
= 0). If A =
̸ 0,
√
write x := ∥A∥2F ∈ (0, 1] and Â := A/ x (∥Â∥F = 1), with τ := Tr(Â) ≥ 0 and q := Tr(Â4 ). Then
t2 = xτ 2 and
2
√
√
2 + 2 cd + (q − cd )x
Jd (Z) ≤ φ(x) :=
.
(1 + τ 2 x)2
p

3


If τ = 0, then φ(x) is convex in x ∈ [0, 1], attaining its maximum at x ∈ {0, 1}. If τ > 0, substituting
y := (1 + τ 2 x)−1 ∈ [(1 + τ 2 )−1 , 1] (so x = 1−y
) transforms φ(x) identically into
τ 2y
φ(x) = 2y 2 + 2

√

cd y +

√
2
q − cd
,
(1
−
y)
τ2

which is a sum of two squares of affine functions of y, hence convex on [(1 + τ 2 )−1 , 1]. Its maximum
therefore occurs at an endpoint: either y = 1 (x = 0, giving 2+2cd , attained at a real tracelessPdiagonal
2+2

λ4

matrix) or y = (1 + τ 2 )−1 (x = 1, i.e., K = 0, Z = Â ∈ Herm(Cd )). Since Jd (Â) = (1+(P λ )2i )2 for
i

the real eigenvalues λi of Â, (3) follows.
Theorem 2.2 (Full-Space Bosonic Gurvits–Barnum Theorem — Universal Cubic Law for All d ≥ 2).
For every integer d ≥ 2, the polynomial
Pd (u) :=

d(d − 1) 3
u + d u2 + d u + 1
2

(4)

is strictly increasing on R and has a unique real root u∗ (d) ∈ [−1, 0) (with u∗ (2) = −1 and
1
u∗ (d) ∈ (− d−1
, 0) for all d ≥ 3). Let
J∗ (d) :=

2 1 + (d − 1)u2∗

2

+ 2 1 + (d − 1)u4∗

1 + (d − 1)u2∗ + (1 + (d − 1)u∗ )2


2 .

2
Then the exact Hilbert–Schmidt radius of the largest PPT ball centered at ρiso = d(d+1)
PSym2
2
inscribed in the full bosonic state space D(Sym (Cd )) is

Rfull (d) := RPPT D(Sym2 (Cd )) =

2


q

2
d(d + 1) J∗ (d) − d(d+1)

(5)

.

In particular:
1. Exact d = 2 coincidence and d = 3 Cardano radical: For d = 2, u∗ (2) = −1 and
1
Rfull (2) = Ru (2) = 2√
(exact separable ball). For d = 3, P3 (u) = (u + 1)3 + 2u3 = 0 yields
6
u∗ (3) = −(1 + 21/3 )−1 ≈ −0.44249, giving Rfull (3) ≈ 0.098091 < Ru (3) =
For every d ≥ 3, Rfull (d) < Ru (d) < RGB (d).

p

5/486 ≈ 0.101430.

2. Three-line constructive sharpness for all d ≥ 2: Indexing the computational basis of Cd as
P
{|0⟩, . . . , |d−1⟩}, set Z∗ ∝ diag(1, u∗ , . . . , u∗ ) normalized to ∥Z∗ ∥F = 1, |ψ∗ ⟩ = d−1
a=0 (Z∗ )aa |aa⟩,
∗
∗
Tr(XS )
Tr(XS )
∗
T
∗
∗
2
XS = PSym2 ((|ψ∗ ⟩⟨ψ∗ |) )PSym2 , X0 = XS − DS PSym2 , and κ∗ = D ∥X ∗ ∥2 . Then ρ∗ =
S

0 F

ρiso − κ∗ X0∗ is diagonal in the standard orthonormal basis {|00⟩, |ψ0i ⟩, |ii⟩, |ψij ⟩} of Sym2 (Cd )
√
(where |ψab ⟩ := |ab⟩+|ba⟩
for 0 ≤ a < b ≤ d − 1) with eigenvalues λj (ρ∗ ) = Nj /(DS N2 − T 2 ) > 0,
2
where T = 1 + (d − 1)u∗ + d(d−1)
u2∗ , N2 = 1 + (d − 1)u2∗ + d(d−1)
u4∗ , and
2
2

d−1
d(d − 1) 3 
u∗ (u∗ − 1) 1 −
u∗ > 0,
2
2

1 − u∗
N|ψ0i ⟩ =
2 − d(d − 1)u3∗ > 0,
2

N|ii⟩,|ψij ⟩ = (1 − u∗ ) (d − 1)u2∗ + u∗ + 1 > 0,

N|00⟩ =

(6)

while ⟨ψ∗ |ρT∗ 2 |ψ∗ ⟩ = 0 and ∥ρ∗ − ρiso ∥F = Rfull (d). Hence ρ∗ (ε) = ρiso − (1 + ε)κ∗ X0∗ ∈
D(Sym2 (Cd )) yields valid entangled NPT bosonic states at distance (1 + ε)Rfull (d) for all
sufficiently small ε > 0.

4


Proof. Step 1 (PPT ball reduction and cone containment). For any ρ = ρiso + ∆ ∈ D(Sym2 (Cd ))
P
P
1
(Tr ∆ = 0) and unit vector |ψ⟩ = Zab |ab⟩, since ρTiso2 = d(d+1)
(Id2 + d|Ω⟩⟨Ω|) (|Ω⟩ = √1d a |aa⟩),
2

Tr(XS )
Tr Z|
> 0 by (1). Hence by Cauchy–Schwarz,
we have ⟨ψ|ρTiso2 |ψ⟩ = 1+|
d(d+1) = DS

s

⟨ψ|∆ |ψ⟩ = Tr(∆X0 ) ≤ ∥∆∥F ∥X0 ∥F = ∥∆∥F
T2

∥XS ∥2F −
2

XS /DS )
so ρT2 ≥ 0 holds whenever ∥∆∥2F ≤ inf ∥Z∥F =1, X0 ̸=0 ∥X ∥(Tr
2 −(Tr X )2 /D
S F

S

S

(Tr XS )2
,
DS

= D2 (sup J1 −1/D ) (when
S

d

S

X0 = 0, i.e., Z ∝ Id , ⟨ψ|∆T2 |ψ⟩ = Tr(∆X0 ) = 0 holds trivially). Notice that J∗ (d) ≥ 3 implies
√1
Rfull (d) ≤
< D1S , so ∥∆∥op ≤ ∥∆∥F ≤ Rfull (d) < D1S guarantees ρiso + ∆ > 0 on
DS 3−1/DS
d
Sym (C ) throughout the entire ball.
2

2+2

P 4
λ

Step 2 (Maximization of Jd over Rd ). By Theorem 2.1, maximize g(λ) = (1+(P λ )2i )2 on the unit
sphere S d−1 = {λ ∈ Rd :
gives

i
P 2
λi = 1}. At any global maximizer λ∗ ∈ S d−1 , setting ∇g(λ∗ ) = 2µ̃λ∗

8(λ∗i )3 − 2µλ∗i − ν = 0

(i = 1, . . . , d),

where the coefficient of (λ∗i )2 vanishes identically! Thus λ∗ takes at most three distinct values.
Suppose for contradiction that λ∗ takes three distinct values α < β < γ. By Vieta’s formula on
8t3 − 2µt − ν = 0, α + β + γ = 0.
• If d = 3, then 3i=1 λ∗i = α + β + γ = 0, so by Newton’s identity (λ∗i )4 = 12 and g(λ∗ ) = 3,
which is strictly beaten by the (1, 2)-split (1, u∗ (3), u∗ (3)) where J∗ (3) > 3 (shown in Step 3).
P

P

• If d ≥ 4, pick one index from each value class and rotate those three coordinates along the
circle C = {x + y + z = 0, x2 + y 2 + z 2 = α2 + β 2 + γ 2 } keeping the remaining d − 3 ≥ 1
P
P
P
coordinates fixed. By Newton’s identity x4 + y 4 + z 4 = 12 (x2 + y 2 + z 2 )2 , λi , λ2i , and λ4i
all stay identically constant on C. Since the tangent vector (γ − β, α − γ, β − α) has all three
entries strictly nonzero, a small nonzero rotation produces a global maximizer with at least
four distinct coordinate values, contradicting the degree-three Lagrange equation.
Hence every global maximizer λ∗ takes at most two distinct values: p copies of a and q = d − p
copies of b (1 ≤ p ≤ d − 1). If d ≥ 4 and 2 ≤ p ≤ d − 2 (so p ≥ 2 and q ≥ 2), then
2(pa4 + qb4 ) = (pa2 + qb2 )2 − p(p − 2)a4 − q(q − 2)b4 − 2pqa2 b2 ≤ (pa2 + qb2 )2 ,
2+2· 1

1
whence g(λ∗ ) ≤ (1+(P λ2 )2 )2 ≤ 3. By contrast, the traceless (1, d − 1)-split with u = − d−1
already
i

achieves 2 + 2cd = 3 + (d−2)(d−3)
> 3 for all d ≥ 4. Moreover, the degenerate (1, d − 1) boundary
d(d−1)
2
case a = 0 (b =
̸ 0) gives g(0, b, . . . , b) = d(d−1)
≤ 1 < 3 (the u → ±∞ limit below). Therefore the

global maximum for every d ≥ 2 occurs on the (1, d − 1)-split λ ∝ (1, u, . . . , u) with finite u ∈ R.
2 )2 +2(1+(d−1)u4 )
Step 3 (Universal cubic law). Writing Jd (1, u, . . . , u) = 2(1+(d−1)u
, direct differen(1+(d−1)u2 +(1+(d−1)u)2 )2
tiation yields
d
16(d − 1)(u − 1) Pd (u)
Jd (1, u, . . . , u) =
3 ,
du
d(d − 1)u2 + 2(d − 1)u + 2
where Pd (u) = d(d−1)
u3 + du2 + du + 1. Its derivative Pd′ (u) = 3d(d−1)
u2 + 2du + d has discriminant
2
2
2
2
2
4d − 6d (d − 1) = −2d (3d − 5) < 0 for all d ≥ 2, so Pd is strictly increasing on R with a unique real
1
d−2
root u∗ (d). Evaluating Pd (− d−1
) = − 2(d−1)
2 ≤ 0 (strictly negative for d ≥ 3) and Pd (0) = 1 > 0
1
locates u∗ (2) = −1 and u∗ (d) ∈ (− d−1
, 0) for all d ≥ 3. Since u − 1 < 0 on (−∞, 1) and Pd
changes sign from − to + at u∗ (d), Jd (1, u, . . . , u) increases on (−∞, u∗ ) and decreases on (u∗ , 1).
On (1, +∞), both (u − 1) > 0 and Pd (u) > 0, so Jd increases strictly toward its leading-u4 asymptote
2 +2(d−1)
2
limu→±∞ Jd = 2(d−1)
= d(d−1)
≤ 1 < 3. Thus u = u∗ (d) is the unique global maximizer
(d−1+(d−1)2 )2

5


Table 1: Exact full-space bosonic PPT balls on D(Sym2 (Cd )) (d = 2, . . . , 7): unique negative root
u3 + du2 + du + 1 = 0, full-space ceiling J∗ (d), full-space PPT radius Rfull (d) versus
u∗ (d) of d(d−1)
2
2 /R2 , and minimal boundary eigenvalue
uniform-marginal radius Ru (d) [1], normalized ratio Rfull
GB
λmin (ρ∗ |Sym2 ) > 0.
d

u∗ (d)

J∗ (d)

Rfull (d)

Ru (d)

2
2
Rfull
/RGB

λmin (ρ∗ )

2
3
4
5
6
7

−1.00000
−0.44249
−0.29938
−0.22833
−0.18507
−0.15578

3.00000
3.05362
3.21926
3.34253
3.43370
3.50316

0.20412
0.09809
0.05662
0.03683
0.02588
0.01918

0.20412
0.10143
0.05929
0.03864
0.02711
0.02004

0.50000
0.69277
0.76941
0.81403
0.84379
0.86519

0.25000
0.09410
0.05308
0.03455
0.02439
0.01817

1
on R. For every d ≥ 3, J∗ (d) > Jd (− d−1
) = 2 + 2cd , and direct rational subtraction against
5

d (d+1)
[1] gives
Ru−2 (d) = (d−1)(d+2)


−2
Rfull
(d) − Ru−2 (d) > DS2 2 + 2cd −

1 
d5 (d + 1)
d(d + 1)2 (d − 2)2
−
=
> 0,
DS
(d − 1)(d + 2)
(d − 1)(d + 2)

2 (d) = 1 − 3 + 2 < 1, proving R
while Ru2 (d)/RGB
full (d) < Ru (d) < RGB (d). At d = 3, P3 (u) =
d2
d3
3
2
3
3
3u + 3u + 3u + 1 = (u + 1) + 2u = 0 gives u∗ (3) = −(1 + 21/3 )−1 .
Step 4 (Three-line constructive sharpness). Passing to the unnormalized scale Ze∗ =
e ∗ onto
e ∗ scale-invariant), the unnormalized projection X
e∗ X
diag(1, u∗ , . . . , u∗ ) (which leaves κ∗ X0∗ = κ
0
S
Sym2 (Cd ) is diagonal in the standard orthonormal basis of Sym2 (Cd ) with eigenvalues e0 = 1 (mult 1),
u2∗ , and squared norm
e1 = u∗ (mult d − 1), and e2 = u2∗ (mult d(d−1)
), trace T = 1 + (d − 1)u∗ + d(d−1)
2
2
d(d−1)
T
1
e∗ − T P
e ∗ = D N −T 2 into ρ∗ = D PSym2 − κ
e ∗ (X
N2 = 1 + (d − 1)u2∗ + 2 u4∗ . Substituting κ
S
DS Sym2 )
S
S 2
N −e T

j
2 = D ∥X
e ∗ ∥2 > 0. Direct
yields λj (ρ∗ ) = DS2N2 −T
S
2 , with strictly positive denominator DS N2 − T
0 F
polynomial factorization gives:


d−1
d−1
d(d − 1) 3 
u∗ (u∗ − 1)(du2∗ + du∗ + 2) =
u∗ (u∗ − 1) 1 −
u∗ > 0,
2
2
2

1 − u∗
2 − d(d − 1)u3∗ > 0,
N2 − u∗ T =
2
h

1 2 3 i
N2 − u2∗ T = (1 − u∗ ) (d − 1)u2∗ + u∗ + 1 ≥ (1 − u∗ ) u∗ +
+
> 0,
2
4

N2 − T =

using Pd (u∗ ) = 0 in the first line (so du2∗ + du∗ + 2 = 1 − d(d−1)
u3∗ > 1) and u∗ < 0 in all three
2
2
d
lines! Since ρ∗ > 0 on Sym (C ), Tr(ρ∗ ) = 1, ∥ρ∗ − ρiso ∥F = Rfull (d), and ⟨ψ∗ |ρT∗ 2 |ψ∗ ⟩ = 0, the ray
Tr(X ∗ )
ρ∗ (ε) = ρiso −(1+ε)κ∗ X0∗ remains a valid state in D(Sym2 (Cd )) with ⟨ψ∗ |ρ∗ (ε)T2 |ψ∗ ⟩ = −ε DSS < 0
for all sufficiently small ε > 0.

3

Universal Antiunitary Concurrence Balls and the Exact
Fermionic Gurvits–Barnum Theorem

Let H ∼
= CN (N ≥ 2) be equipped with an antiunitary involution Θ : H → H (Θ2 = +IN ). Fixing
an orthonormal Θ-real basis (Θ|ea ⟩ = |ea ⟩), any density matrix ρ ∈ D(CN ) has Uhlmann antiunitary
concurrence [12, 13]


CΘ (ρ) := max 0, σ1

N
√ √ T X
√ √ 
ρ ρ −
σi ρ ρT ,

(7)

i=2

where σ1 ≥ σ2 ≥ · · · ≥ σN ≥ 0 denote singular values (equivalently the square roots of√the
eigenvalues of ρ ρ∗ ). Writing ρ = V Λ2 V † with V ∈ U(N ) and Λ = diag(r1 , . . . , rN ) (ri = λi ,
6


2 (d)/R2 (d) (Theorem 2.2) versus uniform-marginal
Figure 1: (a) Full-space bosonic PPT ball Rfull
GB
2
2
slice Ru (d)/RGB (d) [1] across d = 2, . . . , 12, showing the unique d = 2 tie and strict su(d) marginalperturbation drop for all d ≥ 3. (b) Scaled diagonal eigenvalues d2 λ(ρ∗ |Sym2 ) confirming strict
interior positivity λmin (ρ∗ ) > 0 for every d ≥ 2.

√
√ √
λ1 ≥ · · · ≥ λN ≥ 0), since ( ρ)T = V ∗ ΛV T , the matrix ρ ρT = V (ΛV † V ∗ Λ)V T has the exact
same singular values as ΛU Λ, where U := V † V ∗ = V T V ∈ U(N ) is unitary and symmetric. We first
prove a remarkably short, completely general matrix inequality holding for every unitary U ∈ U(N )
(symmetric or not).
Theorem 3.1 (Six-Line Tail Singular-Value Inequality). For every integer N ≥ 2, every diagonal
matrix Λ = diag(r1 , . . . , rN ) with r1 ≥ r2 ≥ · · · ≥ rN ≥ 0, and every unitary matrix U ∈ U(N ), the
singular values σ1 ≥ · · · ≥ σN ≥ 0 of A = ΛU Λ satisfy
N
X

σi (ΛU Λ) ≥

i=2

N
−1
X

(8)

rj+1 rN +1−j .

j=1

Proof. By continuity of singular values, assume rN > 0 so that Λ is invertible. Let A = ΛU Λ =
σ1 |x⟩⟨y| + A⊥ be the separation of the leading singular triple (∥x∥2 = ∥y∥2 = 1, A†⊥ x = 0, A⊥ y = 0),
P
so that σ(A⊥ ) = (σ2 , . . . , σN , 0) and N
i=2 σi (A) = ∥A⊥ ∥1 . Define the rank-(N − 1) matrix
S := Λ−1 A⊥ Λ−1 = U − σ1 (Λ−1 x)(Λ−1 y)† .
For every vector v ∈ (Λ−1 y)⊥ (a subspace of dimension N − 1), Sv = U v and hence ∥Sv∥2 = ∥v∥2 .
By the Courant–Fischer minimax principle for singular values [14], σN −1 (S) ≥ 1. Taking a thin
e S V † with isometries V1 , V2 ∈ CN ×(N −1) (V † V1 = V † V2 = IN −1 )
singular-value decomposition S = V1 Σ
2
1
2
e S = diag(s1 , . . . , sN −1 ) ≥ IN −1 , we factor A = (ΛV1 ) Σ
e S (V † Λ). Let X ∈ C(N −1)×(N −1) and
and Σ
⊥
2
e S V † Λ so that
Y ∈ C(N −1)×(N −1) be the square factors from the polar decompositions of ΛV1 and Σ
2
†
†
e S V Λ) ≥ σj (V Λ) (since Σ
e S ≥ IN −1 ).
σ(A⊥ ) = (σ(XY ), 0), σj (X) = σj (ΛV1 ), and σj (Y ) = σj (Σ
2
2
Taking singular-value decompositions X = U1 ΣX V1† and Y = U2 ΣY V2† with W := V1† U2 ∈ U(N − 1)
and choosing the unitary Q := V2 W † U1† ∈ U(N − 1) gives the completely elementary reverse
trace-norm bound
N
−1
X

∥XY ∥1 ≥ Tr(QXY ) = Tr(W † ΣX W ΣY ) =

i,j=1

σi (X)σj (Y ) |Wij |2 ≥

N
−1
X

σj (X)σN −j (Y ),

j=1

because (|Wij |2 ) is doubly stochastic (hence a convex combination of permutation matrices by the Birkhoff–von Neumann theorem [15]) and every permutation π ∈ SN −1 satisfies
PN −1
PN −1
j=1 σj (X)σπ(j) (Y ) ≥
j=1 σj (X)σN −j (Y ) by the rearrangement inequality. Combining this
7


with the Cauchy–Poincaré interlacing inequality for (N − 1)-column isometries (σj (ΛV1 ) ≥ rj+1 and
σN −j (V2† Λ) ≥ rN +1−j ), we obtain in one line
N
X

σi (ΛU Λ) = ∥A⊥ ∥1 ≥

i=2

N
−1
X

σj (ΛV1 ) σN −j (V2† Λ) ≥

j=1

N
−1
X

rj+1 rN +1−j .

j=1

Corollary 3.2 (Exact Unitary Maximization of Antiunitary Uhlmann Concurrence for All N ≥ 2).
For every integer N ≥ 2 and every ρ ∈ D(CN ) with ordered eigenvalues λ1 ≥ λ2 ≥ · · · ≥ λN ≥ 0,


max CΘ (V ρV † ) = max 0, λ1 −

V ∈U(N )

N
−1 q
X


λj+1 λN +1−j .

(9)

j=1

Proof. Diagonalizing ρ = W Λ2 W † (W ∈ U(N )) and absorbing W into V 7→ V W † , we may assume
2
† ∗
without
√ loss of generality that2 ρ = Λ . For any V ∈ U(N ), setting U = V V† ∈ U(N ) and
ri = λi gives σ1 (ΛU Λ) ≤ ∥Λ∥op = λ1 , so Theorem 3.1 immediately gives CΘ (V ρV ) ≤ max(0, λ1 −
PN −1 p
λj+1 λN +1−j ). Conversely, define the real symmetric orthogonal matrix U∗ ∈ O(N ) ⊂ U(N )
j=1

(U∗ = U∗T = U∗ ) by (U∗ )11 = 1, (U∗ )k+1,k+1 = 1 when N = 2k is even, and 2 × 2 swap blocks 01 10
on each pair (j, N + 2 − j) for 2 ≤ j ≤ ⌊(N + 1)/2⌋. By the real spectral theorem, U∗ = ODOT
for O ∈ O(N ) and D = diag(±1); setting V∗ := D1/2 OT ∈ U(N ) (with (−1)1/2 = i) gives
V∗T V∗ = ODOT = U∗ and simultaneously V∗† V∗∗ = V∗T V∗ = U
= U∗ . Then ΛU∗ Λ is block-diagonal
p∗
with singular values λ1 , (if N = 2k) λk+1 , and two copies of λj λN +2−j for each pair (j, N + 2 − j),
matching the right-hand side of (9) identically (and attaining 0 when the difference is nonpositive,
since CΘ ≥ 0).
Remark 3.3 (Relation to Prior Unitary Concurrence Maximization). Verstraete, Audenaert,
and
√
De Moor [9] established the N = 4 case maxV ∈U(4) C(V ρV † ) = max(0, λ1 − λ3 − 2 λ2 λ4 ) for two
qubits, while Uhlmann [12] and Hildebrand [13] analyzed general antiunitary concurrences without
an all-N closed-form unitary maximum. Theorem 3.1 and Corollary 3.2 provide a six-line all-N
proof holding over all (not merely symmetric) unitaries U ∈ U(N ).
We now prove the exact universal purity threshold and Hilbert–Schmidt ball of zero-concurrence
states in D(CN ) for every dimension N ≥ 3—both even and odd—in just a few lines each.
Theorem 3.4 (Universal Antiunitary Concurrence Ball Theorem for All N ≥ 3). For every integer
N ≥ 3 and every antiunitary involution Θ (Θ2 = +IN ) on CN , define
2
N +2
p∗2 (N ) :=

6


3N + 7





(N = 2k ≥ 4 even),
(10)
(N = 2k + 1 ≥ 3 odd),

s

N −2


r


N (N + 2)
1
RΘ (N ) := p∗2 (N ) −
= s

N

3N − 7




N (3N + 7)

(N even),
(N odd).

Then:
1. Universal zero-concurrence sufficiency: Every density matrix ρ ∈ D(CN ) satisfying
Tr(ρ2 ) ≤ p∗2 (N )—equivalently lying in the state-space ball B( N1 IN , RΘ (N )) ∩ D(CN ) = {ρ ∈
D(CN ) : ∥ρ − N1 IN ∥F ≤ RΘ (N )}—obeys CΘ (ρ) = 0. (Note that the full Euclidean ball
B( N1 IN , RΘ (N )) lies inside D(CN ) iff RΘ (N ) ≤ √ 1
, i.e., N ∈ {3, 4}; for all N ≥ 5,
N (N −1)
1
and characterizes the exact maximal zeroN (N −1)
concurrence state-space ball, i.e., distF ( N1 IN , {ρ ∈ D(CN ) : CΘ (ρ) > 0}) = RΘ (N ).)

RΘ (N ) strictly exceeds the PSD inradius √

8


2. Constructive sharpness for every N ≥ 3: In any Θ-real basis (Θ = K), the explicit
rank-(⌈N/2⌉ + 1) boundary state

 1


1
1

1 i ⊕(k−1)

diag
,
,


k + 1 k + 1 2(k + 1) −i 1
(N )
ρ∗
:=
 4



2
2
3

1 i ⊕(k−1)

,
,
,
diag
−i 1

(N = 2k),
(N = 2k + 1)

3k + 5 3k + 5 3k + 5 2(3k + 5)
(N )

(N )

(N )

lies in D(CN ) with Tr((ρ∗ )2 ) = p∗2 (N ), ∥ρ∗ − N1 IN ∥F = RΘ (N ), and CΘ (ρ∗ ) = 0,
1
1
while replacing the top-left two diagonal entries (a1 , a2 ) (namely ( k+1
) for N = 2k or
, k+1
(N )

4
2
( 3k+5
, 3k+5
) for N = 2k + 1) by (a1 + ε, a2 − ε) produces valid states ρ∗ (ε) ∈ D(CN ) with
(N )

CΘ (ρ∗ (ε)) = 2ε > 0 at purity p∗2 (N ) + O(ε).
Proof. (1) Case N = 2k even (k ≥ 2): two-line proof. Supposepρ ∈ D(C2k ) has CΘ (ρ) > 0. By
P
Corollary 3.2, its ordered eigenvalues satisfy λ1 − λk+1 > 2 kj=2 λj λ2k+2−j ≥ 0, so
k
k q
2
X
X
1
λj λ2k+2−j
≥ 2
λj λ2k+2−j .
(λ1 − λk+1 )2 > 2
2
j=2
j=2

Setting S1 = λ1 + λk+1 and uj = λj + λ2k+2−j (j = 2, . . . , k), the cross terms ±2
cancel identically:
Tr(ρ2 ) =

2k
X
i=1

λ2i =

Pk

j=2 λj λ2k+2−j

k
X

1 2 1
u2j − 2λj λ2k+2−j
S1 + (λ1 − λk+1 )2 +
2
2
j=2

S1 + kj=2 uj
2 + (k − 1)

k
X
1
> S12 +
u2j ≥
2
j=2

P

2

=

1
2
=
.
k+1
N +2

(1) Case N = 2k + 1 odd (k ≥ 1): four-line proof via anpexact quartic identity.p Suppose
P
ρ ∈ D(C2k+1 ) has CΘ (ρ) > 0, so by Corollary 3.2, λ1 > 2 k+1
λj λ2k+3−j . Let cj := λj , dj :=
j=2
p
Pk+1
λ2k+3−j (j = 2, . . . , k + 1), T := 2 j=2 cj dj ≥ 0, and δ := λ1 − T > 0. Setting rj := (cj + dj )2 ≥ 0
2c d

and θj := rjj j ∈ [0, 21 ] (with θj = 0 if rj = 0), we have S :=
c2j + d2j = (1 − θj )rj , and
c4j + d4j = (c2j + d2j )2 − 2c2j d2j =


j=2 rj = 1 − δ ∈ [0, 1), T =

Pk+1

j=2 θj rj ,

Pk+1

1 
1 − 2θj + θj2 rj2 .
2

We invoke the exact one-line polynomial identity valid for every θ ∈ [0, 21 ]:

1


5 2
1
5 2
1
1
1 − 2θ + θ2 = 1 − θ − θ2 + θ
− θ ≥ 1 − θ − θ2 .
2
4
16
2
4
16

(11)

k+1
1
5
5
2
2
2 2
2
Since k+1
j=2 (θj rj ) ≤ T and Cauchy–Schwarz on k terms gives
j=2 (1 − 4 θj ) rj ≥ k (S − 4 T ) ,
1 2
15
1
15
2
2
2
setting W := λ1 = T + δ > 0 and noting (T + δ) − 16 T = 16 W + 16 δ(2T + δ) > 16 W yields

P

P

Tr(ρ2 ) = W 2 +

k+1
X

(c4j + d4j ) >

j=2

5 2
15 2 1 
W +
S− T .
16
k
4

Observe that S − 54 T = (1 − δ) − 54 (W − δ) = 1 − 54 W + 14 δ. If 1 − 54 W ≥ 0, then (1 − 54 W + 14 δ)2 ≥
(1 − 54 W )2 , giving
Tr(ρ2 ) >

5 2
3
3k + 5  5
5 2
3
6
15 2 1 
W +
1− W
=
+
W−
≥
=
;
16
k
4
3k + 5
5k
4
3k + 5
3k + 5
3N + 7

15
3
if instead 1 − 54 W < 0, then W > 54 , so Tr(ρ2 ) > 16
W 2 > 53 > 38 ≥ 3k+5
for every k ≥ 1.

9


1 i is positive semidefinite with eigenvalues (c, 0)
(2) Sharpness. Each 2 × 2 block Bc = 2c −i
1


(N )

(N )

(N )

and satisfies Bc Bc∗ = 0 identically! Hence ρ∗ ≥ 0, Tr(ρ∗ ) = 1, Tr((ρ∗ )2 ) = p∗2 (N ), and


(N ) (N )
1
1
16
4
4
ρ∗ (ρ∗ )∗ is diagonal with nonzero entries (k+1)
for N = 2k or (3k+5)
2 , (k+1)2
2 , (3k+5)2 , (3k+5)2
(N )

for N = 2k + 1, giving CΘ (ρ∗ ) = 0. Perturbing the first two diagonal entries by ±ε (ε > 0 small)
(N )
preserves ρ∗ (ε) ≥ 0 and Tr = 1 while yielding nonzero singular values {a1 + ε, a2 − ε} for even
N and {a1 + ε, a2 , a2 − ε} (sorted in descending order a1 + ε > a2 > a2 − ε) for odd N , giving
(N )
CΘ (ρ∗ (ε)) = 2ε > 0 in both parities.
Remark 3.5 (One-Line Sum-of-Squares Proof for N = 3). For N = 3 (k = 1), Theorem 3.4 also
follows from the one-line polynomial identity 8(x2 + y 2 + z 2 ) − 3(x + y + z)2 = 3(x − y − z)2 + 2(x2 −
√
4yz) + 2(y − z)2 ≥ 0 whenever x ≥ 2 yz.
Corollary 3.6 (Exact Fermionic Gurvits–Barnum Theorem & Tri-Particle Unification). Specializing
Theorem 3.4 to the three physical two-particle quantum systems governed by an antiunitary concurrence
involution Θ (Θ2 = +IN ) yields:
1. Two Bosonic Qubits (Sym2 (C2 ), N = 3, Θ = (σy ⊗ σy )K): Exact separable ball p2 (ρ) ≤ 38 ,
1
Rsep = 2√
, independently recovering Theorem 2.2(1) at d = 2.
6
2. Two Distinguishable Qubits (C2 ⊗ C2 , N = 4, Θ = (σy ⊗ σy )K): Exact separable ball
1
, recovering the classical Gurvits–Barnum two-qubit ball [6].
p2 (ρ) ≤ 13 , Rsep = 2√
3
3. Two Fermions in Four Modes (Λ2 (C4 ), N = 6, Θ = D4 K): The Hodge-star involution
D4 (D42 = I6 , D4T = D4 ) is unitarily congruent to I6 (U T D4 U = I6 ), so the exact maximal
fermionic-separable (Slater-rank-1 convex hull) state-space ball B( 16 I6 , R) ∩ D(Λ2 (C4 )) has
exact purity threshold p2 (ρ) ≤ 14 and exact distance to entangled states
Rsep D(Λ2 (C4 )) =


1
√
2 3


2
Rsep
=

1
.
12

(12)

2 (N ) ≤ 1 with equality if and only if N ∈ {4, 6}:
Moreover, across all integers N ≥ 3, RΘ
12
1
two distinguishable qubits and two four-mode fermions share the unique global peak radius 2√
!
3

Proof. Items (1)–(2) and (12) follow immediately from Theorem 3.4 and [8, 10]: for D4 acting on the
standard basis (e01 , e02 , e03 , e12 , e13 , e23 ) by e01 ↔ e23 , e02 ↔ −e13 , e03 ↔ e12 , the explicit unitary
matrix U with columns
e01 + e23 i(e01 − e23 ) e02 − e13 i(e02 + e13 ) e03 + e12 i(e03 − e12 )
√
√
√
√
√
√
,
,
,
,
,
2
2
2
2
2
2
satisfies U † U = I6 and U T D4 U = I6 , mapping ρ 7→ ρ′ = U † ρU with ρD4 ρ∗ D4 = U ρ′ (ρ′ )∗ U †
and preserving ∥ρ − 16 I6 ∥F . For uniqueness of the global peak, for even N = 2k ≥ 4 we have
(k−2)(k−3)
1
2
12 − RΘ (2k) = 12k(k+1) ≥ 0 with equality iff k ∈ {2, 3} (N ∈ {4, 6}); for every odd N ≥ 3 we have
3(N −5)2 +N +9
1
2
12 − RΘ (N ) = 12N (3N +7) > 0.

4

Five-Layer Independent Verification and Reproducibility

Every theorem in this manuscript is completely proved by hand with zero computer enumeration; all
algebraic identities, rational certificates, boundary states, and numerical stress tests are independently
verified across five layers in the companion MIT repository (https://github.com/lluiseriksson/
full-bosonic-fermionic-gurvits-barnum-balls):
• Layer 1 (AST-Pure Exact-Q/Z Verifier): verify_boson_fermion_gurvits_barnum.py
executes 16/16 exact rational/integer checks (C01–C16) with zero floating-point literals, zero
complex literals, and zero ast.Div nodes, emitting SHA-256 digests to MANIFEST.json.
10


Table 2: Universal antiunitary Uhlmann concurrence balls across dimensions N = 3, . . . , 8 (The2 (N ),
orem 3.4 and Corollary 3.6): dimension N , exact purity threshold p∗2 (N ), squared radius RΘ
Hilbert–Schmidt radius RΘ (N ), boundary rank ⌈N/2⌉ + 1, and physical quantum realization.
(N )

N

Exact p∗2 (N )

2
Exact RΘ
(N )

RΘ (N )

rank(ρ∗ )

Physical realization

3
4
5
6
7
8

3/8
1/3
3/11
1/4
3/14
1/5

1/24
1/12
4/55
1/12
1/14
3/40

0.20412
0.28868
0.26968
0.28868
0.26726
0.27386

3
3
4
4
5
5

Two bosonic qubits Sym2 (C2 )
Two distinguishable qubits C2 ⊗ C2 (peak)
General 5-dim antiunitary system
Two fermions in 4 modes Λ2 (C4 ) (peak)
General 7-dim antiunitary system
General 8-dim antiunitary system

Figure 2: (a) Universal critical purity p∗2 (N ) separating even (2/(N + 2)) and odd (6/(3N + 7))
dimensions across N = 3, . . . , 14 (Theorem 3.4). (b) Exact Hilbert–Schmidt radius RΘ (N ) displaying
1
the unique global peak coincidence Rsep (C2 ⊗C2 ) = Rsep (Λ2 (C4 )) = 2√
at N ∈ {4, 6} (Corollary 3.6).
3
• Layer 2 (Zero-Import Constructive Lean 4.36.0): lean/FullBosonFermionGurvits
Barnum.lean proves 36 standalone theorems (t01–t36) under -DwarningAsError=true with
0 sorryAx and 0 Classical.choice (audited via #print axioms on all 36 theorems), formalizing the universal cubic discriminant and monotonicity, the (p, q)-split elimination, the
three-branch positivity factorizations of ρ∗ , the even-N purity cancellation (N = 4, 6, 8), the
odd-N quartic identity (11) and quadratic minimum to 6/(3N + 7), the N = 3 SOS identity,
and the unique global peak at N ∈ {4, 6}.
• Layer 3 (Adversarial pytest): tests/test_adversarial.py stress-tests trace-general
Sym2 (Cd ) identities, non-normal BFGS optimization over Cd×d (d = 2, . . . , 5), explicit fullspace NPT boundary states ρ∗ (ε) (d = 2, . . . , 7), the tail singular-value bound across U(N )
(N = 2, . . . , 7), Uhlmann concurrence balls and Hodge-star equivalence (N = 3, . . . , 8), table
decimals, and Lean source integrity.
• Layer 4 & Layer 5: scripts/generate_figures.py produces Figures 1–3 at 300 DPI;
four-pass pdflatex and bibtex compile this manuscript with 0 overfull boxes and 0 warnings.

5

Open Problems

Open Problem 5.1 (Exact Fermionic Slater-Separable Ball in D(Λ2 (Cd )) for d ≥ 5). Corollary 3.6
1
determines the exact maximal fermionic-separable state-space ball Rsep (D(Λ2 (C4 ))) = 2√
(p2 ≤ 14 )
3
via the Hodge-star concurrence on Λ2 (C4 ). For d ≥ 5 (dim Λ2 (Cd ) = d2 ≥ 10), where Slater-rank-1
separability is no longer captured by a single antiunitary involution [11], what is the exact distance


11


Figure 3: (a) Numerical audit of the six-line tail singular-value inequality N
i=2 σi (ΛU Λ) ≥
PN −1 p
λj+1 λN +1−j (Theorem 3.1) over 1,200 unitaries in U(4) and U(6). (b) Two-dimensional
j=1
cross-section of D(Λ2 (C4 )) centered at 16 I6 spanned by the orthonormal traceless directions
√
(6)
(6)
E1 = diag(1, −1, 0, 0, 0, 0)/ 2 and E2 = (ρ∗ − 61 I6 )/∥ρ∗ − 16 I6 ∥F in the Hodge-canonical ba1
sis, showing the exact maximal fermionic-separable state-space ball B( 16 I6 , 2√
) ∩ D(Λ2 (C4 )) tangent
3
P

(6)

to the rank-4 state ρ∗ while the Euclidean circle exits the PSD cone along the side flanks.
2
PΛ2 to the nearest fermionic-entangled state?
from d(d−1)

Open Problem 5.2 (Full-Space Bosonic Separable vs. PPT Ball for d ≥ 3). Theorem 2.2 proves
that Rfull (d) is the exact inscribed PPT ball radius in D(Sym2 (Cd )) for all d ≥ 2, coinciding with
the separable ball at d = 2. For d ≥ 3, is every state inside the full-space ball ∥ρ − ρiso ∥F ≤ Rfull (d)
separable, or do PPT entangled bosonic states exist arbitrarily close to radius Rfull (d)?
Open Problem 5.3 (Multipartite Bosonic PPT Balls in D(Symk (Cd )) for k ≥ 3). Can the tracegeneral contraction identities and convex Cartesian-split reduction of Theorem 2.1 be generalized
to determine the exact inscribed 1 | (k − 1) PPT ball radius in D(Symk (Cd )) for k-boson states
(k ≥ 3)?

References
[1] Lluis Eriksson. Sharp sld (C) Cartesian-split Frobenius inequalities, exact inscribed PPT balls in
bosonic quantum state spaces Sym2 (Cd ) for all d ≥ 2, and the SU(2) spectral partial-transpose
inversion law, 2026. AIRR Preprint ARR-2026-310BSNTDS284MSRM.
[2] Asher Peres. Separability criterion for density matrices. Physical Review Letters, 77(8):1413–1415,
1996.
[3] Michał Horodecki, Paweł Horodecki, and Ryszard Horodecki. Separability of mixed states:
Necessary and sufficient conditions. Physics Letters A, 223(1–2):1–8, 1996.
[4] Karol Życzkowski, Paweł Horodecki, Anna Sanpera, and Maciej Lewenstein. Volume of the set
of separable states. Physical Review A, 58(2):883–892, 1998.
[5] Guillaume Aubrun and Stanisław J. Szarek. Tensor products of convex sets and the volume of
separable states on n qudits. Physical Review A, 73(2):022109, 2006.
[6] Leonid Gurvits and Howard Barnum. Largest separable balls around the maximally mixed
bipartite quantum state. Physical Review A, 66(6):062311, 2002.

12


[7] Leonid Gurvits and Howard Barnum. Separable balls around the maximally mixed multipartite
quantum states. Physical Review A, 68(4):042312, 2003.
[8] William K. Wootters. Entanglement of formation of an arbitrary state of two qubits. Physical
Review Letters, 80(10):2245–2248, 1998.
[9] Frank Verstraete, Koenraad Audenaert, and Bart De Moor. Maximally entangled mixed states
of two qubits. Physical Review A, 64(1):012316, 2001.
[10] John Schliemann, J. Ignacio Cirac, Marek Kuś, Maciej Lewenstein, and Daniel Loss. Quantum
correlations in two-fermion systems. Physical Review A, 64(2):022303, 2001.
[11] Kai Eckert, John Schliemann, Dagmar Bruß, and Maciej Lewenstein. Quantum correlations in
systems of indistinguishable particles. Annals of Physics, 299(1):88–127, 2002.
[12] Armin Uhlmann. Fidelity and concurrence of conjugated states. Physical Review A, 62(3):032307,
2000.
[13] Roland Hildebrand. Concurrence revisited. Journal of Mathematical Physics, 48(10):102108,
2007.
[14] Roger A. Horn and Charles R. Johnson. Topics in Matrix Analysis. Cambridge University
Press, 1991.
[15] Rajendra Bhatia. Matrix Analysis. Springer, 1997.

13

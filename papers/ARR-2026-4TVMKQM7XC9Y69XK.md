# Zero-Curvature Log-Sobolev Inequalities, Single-Exponential Coupling Bounds, and Quantized-Flux Blow-Up in Two-Dimensional Lattice Yang-Mills Theory

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-4TVMKQM7XC9Y69XK/](https://airr.science/papers/ARR-2026-4TVMKQM7XC9Y69XK/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-4TVMKQM7XC9Y69XK/ARR-2026-4TVMKQM7XC9Y69XK-v1.pdf](https://airr.science/papers/ARR-2026-4TVMKQM7XC9Y69XK/ARR-2026-4TVMKQM7XC9Y69XK-v1.pdf)
- **AIRR Identifier:** `ARR-2026-4TVMKQM7XC9Y69XK` (`v1`) · **Date:** `2026-12-20` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics, Mathematics and Formal Verification, Formal verification
- **Keywords:** mathematics, exact rational verification, Lean 4, m4paper34
- **AIRR-RATING-1.4 Screening:** 7.30/10 (7★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20264tvmkqm7xc9y69xk.v1](https://n2t.net/ark:/77985/a1arr20264tvmkqm7xc9y69xk.v1)

## How to Cite

> Lluis Eriksson (2026). Zero-Curvature Log-Sobolev Inequalities, Single-Exponential Coupling Bounds, and Quantized-Flux Blow-Up in Two-Dimensional Lattice Yang-Mills Theory. AIRR.SCIENCE, ARR-2026-4TVMKQM7XC9Y69XK (v1). https://airr.science/papers/ARR-2026-4TVMKQM7XC9Y69XK/

```bibtex
@article{arr_2026_4tvmkqm7xc9y69xk,
  author  = {Lluis Eriksson},
  title   = {{Zero-Curvature Log-Sobolev Inequalities, Single-Exponential Coupling Bounds, and Quantized-Flux Blow-Up in Two-Dimensional Lattice Yang-Mills Theory}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-4TVMKQM7XC9Y69XK (v1)},
  url     = {https://airr.science/papers/ARR-2026-4TVMKQM7XC9Y69XK/},
}
```

## Abstract

Piazza and Shen (2026) recently proved a volume-uniform logarithmic Sobolev inequality (LSI) for two-dimensional (N) Wilson lattice Yang-Mills theory at arbitrary inverse coupling, explicitly leaving open abelian and flat-factor gauge groups such as (1) (2) (Remark~1.2, p.~2 of arXiv:2610.35286v1). Their generic minorization leads to a double-exponential coupling dependence (c N^2| |\,e^2N^2| |) (derived from their eqs.~(2.1) to~(2.3) and~(5.4)), and their Section~7 proves a polynomial lower bound C_LS c ^1/3 for (4k). We address these three directions with explicit scope: enumerate[leftmargin=1.8em,itemsep=2pt,topsep=2pt] Curvature-free all-group universality (Theorems~ thm:scan-lsi and~ thm:all-groups). Combining a systematic-scan weak-interaction LSI on finite products of compact connected Riemannian manifolds (in the spirit of Otto-Reznikoff and Zegarli\'nski, with no curvature hypothesis) with two-scale axial-tree block disintegration, we prove a volume-uniform LSI for every compact connected Lie group G (including (1) (2), (N), (N), (N), (N), (N), exceptional groups, and finite products) and every C^2 class-function plaquette action V: G (Wilson, fundamental-adjoint, Villain/heat-kernel, and mixed actions). Along the way, an elementary determinant-fibration proof establishes 1/N C_LS((N)) 2/N for Haar measure on (N) (N 2). Single-exponential coupling bounds for three actions (Theorem~ thm:single-exp). Replacing generic Doeblin minorization with exact harmonic analysis (and recalling a classical-type Riccati upper bound for modified Bessel ratios, cf.~Amos 1974), we lower the volume-uniform LSI constant from double-exponential (c t e^2t) to (O((1+| |)^2 (2+| |))) with explicit constants C_0=1400 (2D (1) Wilson), C_1=2000 (2D (1) Villain/heat-kernel), and C_2=3400 (2D (2) heat-kernel). For (N) Wilson (N 2), our generic Theorem~ thm:all-groups bound remains doub

## Full Text

AIRR.SCIENCE · ARR-2026-4TVMKQM7XC9Y69XK v1 [Mathematics] 20 Dec 2026

Zero-Curvature Log-Sobolev Inequalities,
Single-Exponential Coupling Bounds, and
Quantized-Flux Blow-Up in Two-Dimensional Lattice
Yang-Mills Theory

Lluis Eriksson
December 2026

Abstract
Piazza and Shen (2026) recently proved a volume-uniform logarithmic Sobolev inequality
(LSI) for two-dimensional SU(N ) Wilson lattice Yang-Mills theory at arbitrary inverse coupling β ∈ R, explicitly leaving open abelian and at-factor gauge groups such as U(1) ∼
= SO(2)
(Remark 1.2, p. 2 of arXiv:2610.35286v1). Their generic minorization leads to a double2
exponential coupling dependence exp(cN 2 |β| e2N |β| ) (derived from their eqs. (2.1) to (2.3)
and (5.4)), and their Section 7 proves a polynomial lower bound CLS ≥ cβ 1/3 for SU(4k). We
address these three directions with explicit scope:
1. Curvature-free all-group universality (Theorems 2.2 and 3.5). Combining a
systematic-scan weak-interaction LSI on nite products of compact connected Riemannian manifolds (in the spirit of Otto-Rezniko and Zegarli«ski, with no curvature hypothesis) with two-scale axial-tree block disintegration, we prove a volume-uniform LSI for
every compact connected Lie group G (including U(1) ∼
= SO(2), U(N ), SU(N ), SO(N ),
Sp(N ), Spin(N ), exceptional groups, and nite products) and every C 2 class-function
plaquette action V : G → R (Wilson, fundamental-adjoint, Villain/heat-kernel, and
mixed actions). Along the way, an elementary determinant-bration proof establishes
1/N ≤ CLS (U(N )) ≤ 2/N for Haar measure on U(N ) (N ≥ 2).
2. Single-exponential coupling bounds for three actions (Theorem 4.2). Replacing
generic Doeblin minorization with exact harmonic analysis (and recalling a classical-type
Riccati upper bound for modied Bessel ratios, cf. Amos 1974), we lower the volumeuniform LSI constant from double-exponential exp(cte2t ) to exp(O((1 + |β|)2 log(2 + |β|)))
with explicit constants C0 = 1400 (2D U(1) Wilson), C1 = 2000 (2D U(1) Villain/heatkernel), and C2 = 3400 (2D SU(2) heat-kernel). For SU(N ) Wilson (N ≥ 2), our generic
Theorem 3.5 bound remains double-exponential, and extending harmonic-analysis bounds
to SU(N ) Wilson remains open.
3. Quantized-ux exponential blow-up (Theorem 5.2). Via smooth gauge-invariant
cutos in quantized-ux basins, we upgrade the β 1/3 lower bound (for SU(4k) with 4k ≥
8; for SU(4) only a polynomial lower bound is known) to exponential blow-up for the
gauge-invariant Poincaré constant CPgi : lim inf β→∞ β −1 log supL CPgi ≥ 2 (U(1) Wilson)
and ≥ π 2 /2 (U(1) Villain/HK); lim inf β→∞ (N 2 β)−1 log supL CPgi ≥ 1 − cos(π/N ) (U(N ),
N ≥ 1); and a center-ux trichotomy for SU(N ) with rate ≥ ∆N > 0 (N ≥ 5).
All tabulated bounds and supporting elementary algebraic/combinatorial checks are veried
across three complementary layers (Appendix A): a zero-oat exact rational verier, 42 pureInit Lean 4.36.0 lemmas (about 7 substantive inductive/algebraic lemmas plus elementary
arithmetic checks, axioms printed via #print axioms to a subset of {propext, Quot.sound}
with fresh kernel replay), and a 60-digit mpmath check suite.

1


1 Introduction
Let G be a compact connected Lie group equipped with a bi-invariant Riemannian metric and
normalized Haar probability measure dg . On the two-dimensional discrete torus ΛL = (Z/LZ)

2

+
+
(L ≥ 1) with positively oriented edge set EL and plaquette set PL , a lattice gauge measure with
2
class-function action V ∈ C (G) is dened by


µL,V (dU ) =

1
ZL,V



X
 Y
exp
V (Up )
dUe ,
+
p∈PL

(1)

+
e∈EL

where Up ∈ G is the ordered product of the four link variables around plaquette p (well-dened
up to conjugation because V is a class function). Important specializations include:

 Wilson action: V (g) = N β Re Tr(g) on SU(N ) or U(N ), and V (eiθ ) = β cos θ on U(1);
 Villain / heat-kernel action: exp(V (g)) = pt (g) with t = 1/β > 0, where pt is the heat kernel
t∆/2 on
on G. We follow the standard conventions of the cited literature: pt is generated by e
2
U(1) (modes e−tk /2 ) and by et∆ on SU(2) (modes e−tj(j+2)/2 ; see [7, 6, 8]). Consequently,
the parameter β = 1/t diers by a factor of 2 in the Laplacian time normalization between
Theorems 4.2(2) and 4.2(3).

 Mixed actions:

nite linear combinations of irreducible characters, such as fundamental-

adjoint or Symanzik-improved potentials.
For a probability measure

ν on a smooth Riemannian manifold M , the entropy of f 2 is

Entν (f 2 ) := ν(f 2 log f 2 ) − ν(f 2 ) log ν(f 2 ) (with 0 log 0 = 0). Following Gross [10], we say ν
satises a logarithmic Sobolev inequality LSI(ρ) (with ρ > 0) if for every smooth f : M → R,
Entν (f 2 ) ≤

2
ν(|∇f |2 ),
ρ

and we denote by CLS (ν) the inmal constant C such that Entν (f

(2)

2 ) ≤ 2C ν(|∇f |2 ) holds for

all smooth f (so LSI(ρ) means CLS (ν) ≤ 1/ρ). By standard density on compact manifolds, (2)
extends immediately to all f ∈ W

1,2 (M ), and in particular to all C 1 functions. Likewise, C

P (ν)
2
CP (ν) ν(|∇f | )), which satises CP (ν) ≤

≤
CLS (ν) by standard linearization [3], and CPgi (µL,V ) denotes the restriction to gauge-invariant

denotes the optimal Poincaré constant (Varν (f )

smooth observables. (For background on probabilistic lattice Yang-Mills theory, see [5].)

1.1

Context and open problem

Log-Sobolev inequalities for lattice Yang-Mills measures were established in all dimensions at
strong coupling (|β| suciently small) by Shen, Zhu, and Zhu [19]. In two dimensions, Piazza and
Shen [17] recently broke through the strong-coupling barrier for G = SU(N ) (N ≥ 2), proving a
volume-uniform LSI for every xed β ∈ R via a two-scale axial-tree block disintegration (inspired
by [4, 11, 16]). Their proof applies the Bakry-Emery criterion [2] to the coarse marginal law µ̄(ds),
which requires a strictly positive lower bound on the Ricci curvature of G.

Consequently, [17,

Remark 1.2, p. 2] explicitly notes that their argument extends to SO(N ) (N ≥ 3), However, since

we rely on G having uniform positive Ricci curvature, our method does not extend to G = U(1)
(or equivalently, G = SO(2)) without further ideas. The same obstruction blocks U(N ) (whose
central U(1) direction is at), all non-semisimple compact connected Lie groups, and products
containing torus factors.
Two further quantitative questions are left open in [17] (all citations refer to version v1 of
arXiv:2610.35286):

= N 2 |β| ([17, eq. (2.1), p. 2]), the authors write
r = 1− 21 e−2t , w = (1−r)+rv with v = (w− 12 e−2t )/r, and prove w∗k = 1+rk−1 (w−1)∗v ∗(k−1)

1. Upper-bound coupling growth.

Setting t

2


([17, eq. (2.2), p. 3]) and max{∥w

∗k − 1∥ , ∥∇w ∗k ∥ , ∥ Hess w ∗k ∥ } ≤ M r k−1 ([17, eq. (2.3),
∞
∞
∞

2t from the proof of Lemma 2.2. Together with the Holley-Stroock block

p. 3]), with M ≥ e

4tn ([17, eq. (5.4), p. 8]), the required block area n = m2 grows exponentially in
factor K = e

t, forcing a double-exponential LSI constant exp(cte2t ).
2. Lower-bound coupling growth.

[17, Section 7, pp. 10 to 12] considers a degenerate cubic

3

critical point H(x) = H(x̂) + O(|x − x̂| ) ([17, eq. (7.1), p. 11]) for G = SU(4k), yielding

CLS (µL,N,β
1.2

) ≥ cβ 1/3 as β → ∞, and notes that stronger blow-up mechanisms may exist.

Main results

This paper addresses these three directions in a unied, self-contained framework (explicitly noting
that SU(N ) Wilson for N

≥ 2 remains double-exponential and that the coupling-exponent gap

and SU(2), SU(3) lower bounds remain open; see Section 6):

 Theorem 2.2 (Section 2) records an elementary systematic-scan proof of the weak-interaction
LSI on nite products of compact connected Riemannian manifolds (under the Schur condition

α < 1/2, adapted from the classical frameworks of Zegarli«ski [21] and Otto-Rezniko [16]),
requiring no Ricci curvature hypothesis. The new mathematical contributions of this paper
lie in Theorems 3.5, 4.2, and 5.2 together with Lemma 3.1.

 Theorem 3.5 (Section 3) applies Theorem 2.2 to two-scale axial-tree block disintegration
(with a self-contained tree-integration proof in Lemma 3.4 valid for all compact Lie groups

G), proving a volume-uniform LSI for every compact connected Lie group G and every C 2 class
function V : G → R, including explicit constants via Lemma 3.1 (1/N ≤ CLS (U(N )) ≤ 2/N
for N ≥ 2). We also record the exact boundary-edge count |SB | = (k1 + 1)(k2 + 1) on
remainder blocks with sides in [m, 2m − 1].
 Theorem 4.2 (Section 4) drops the coupling growth from double-exponential to exp(Cj (1 +
|β|)2 log(2 + |β|)) for 2D U(1) Wilson (using a self-contained proof of a classical-type Bessel
ratio bound, cf. [1]), 2D U(1) Villain/heat-kernel, and 2D SU(2) heat-kernel actions, with
exact rational certicates summarized in Table 1.

 Theorem 5.2 (Section 5) proves exponential β → ∞ lower bounds for CPgi (hence CLS ) in
2
2D U(1) Wilson (exponent ≥ 2), 2D U(1) Villain/heat-kernel (exponent ≥ π /2), 2D U(N )
Wilson (exponent ≥ 1 − cos(π/N ) for all N ≥ 1), and 2D SU(N ) Wilson for every N ≥ 5,
completing the center-ux trichotomy alongside [17]'s N = 4 cubic point.

2 Self-Contained Systematic-Scan LSI Criterion
We begin with an elementary curved-manifold weak-interaction criterion that replaces BakryEmery positive Ricci curvature on the coarse marginal law. General weak-interaction LSI criteria
for compact spin systems are classical (Zegarli«ski [21], Otto-Rezniko [16, Theorem 1], which
requires only positive deniteness of the comparison matrix and thus allows α < 1 under Schur's
test). Here we give a short, fully explicit systematic-scan proof under the stronger Schur condition

α < 1/2, which suces with ample room for the super-exponentially small block interactions of
Section 3.

Lemma 2.1 (Sub-Gaussian covariance bound via Herbst's argument). Let ν be a probability
measure on a compact connected smooth Riemannian manifold
ρ > 0. Then for every u, h ∈ C 1 (M ),

Covν (u2 , h) ≤

M satisfying LSI(ρ) for some

p
2∥∇h∥∞ p
ν(u2 ) ν(|∇u|2 ).
ρ

3

(3)


2
Proof. If ν(u ) = 0 or L := ∥∇h∥∞ = 0, both sides vanish. Otherwise set h̃ := h − ν(h) and
th̃
th̃/2

ψ(t) := log ν(e ) for t ∈ R. Applying LSI(ρ) to f = e
gives
 2


2
t
L2 t2 ψ(t)
ψ(t)
′
th̃
2 th̃
e
tψ (t) − ψ(t) = Entν (e ) ≤ ν
|∇h| e
≤
e .
ρ
4
2ρ

d
′
2
2
Hence
dt ψ(t)/t = (tψ (t) − ψ(t))/t ≤ L /(2ρ) for t > 0. Since limt→0+ ψ(t)/t = ν(h̃) = 0,
2
2
integrating yields ψ(t) ≤ L t /(2ρ) for all t > 0; replacing h by −h extends this to all t ∈ R.
u2
Now let dν̃ :=
dν and dνt := eth̃−ψ(t) dν . By Jensen's inequality on − log, we have
ν(u2 )
ν̃(log(dνt /dν̃)) ≤ 0, giving the Donsker-Varadhan bound (using the density extension of LSI(ρ)
1
to C (M ) noted in Section 1)
t ν̃(h̃) − ψ(t) ≤ KL(ν̃∥ν) =
Therefore, for all t ∈ R,

Entν (u2 )
2 ν(|∇u|2 )
≤
.
ν(u2 )
ρ ν(u2 )

L2 2
2 ν(|∇u|2 )
t − ν̃(h̃) t +
≥ 0.
2ρ
ρ ν(u2 )

Nonpositivity of the discriminant gives ν̃(h̃)

2
2 ≤ 4 · L2 · 2 ν(|∇u| )
2ρ
ρ ν(u2 )

2

2

ν(|∇u| )
= 4L
. Taking square
ρ2 ν(u2 )

2

roots and multiplying by ν(u ) yields (3).

Theorem 2.2 (Systematic-scan LSI on compact product manifolds). Let M = M1 ×· · ·×MK be a
nite product of compact connected smooth Riemannian manifolds with normalized product volume
Q
−1 e−H(x) dx with H ∈ C 2 (M ), and denote by µ (dx | x ) ∝
dx = K
i
i
−i
i=1 dxi . Let µ(dx) = Z
e−H(xi ,x−i ) dxi the single-site conditional probability measures. Suppose there exist ρ1 , . . . , ρK > 0
and symmetric κij = κji ≥ 0 (i ̸= j , κii = 0) such that:
1. Every µi (· | x−i ) satises LSI(ρi ) uniformly in x−i ∈

Q

j̸=i Mj ;

2. For all i ̸= j and all x ∈ M , sup∥vi ∥=∥vj ∥=1 |∇i,vi ∇j,vj H(x)| ≤ κij ;

√

3. Writing Bij := κij /

ρi ρj (i ̸= j ) and Bii := 0, the Schur row sum satises
α := max

1≤i≤K

X
j̸=i

1
Bij < .
2

(4)

Then for every smooth f : M → R,

K

Entµ (f 2 ) ≤

K

X


2 X 1
2
µ |∇j f |2 ≤
µ |∇j f |2 ,
1 − 2α
ρj
ρmin (1 − 2α)
j=1

(5)

j=1

where ρmin := min1≤j≤K ρj .

p

f 2 + ε2 ∈ C ∞ (M ), noting that u ≥ ε and
Proof. Fix a smooth f : M → R. For ε > 0, set u :=
2
f
|∇j u|2 = f 2 +ε2 |∇j f |2 ≤ |∇j f |2 pointwise. By homogeneity we may assume µ(u2 ) = 1.
For each i ∈ {1, . . . , K}, let Pi g(x) := µi (g)(x−i ) be the conditional expectation resampling
coordinate i, and dene the systematic-scan operator Q := PK · · · P2 P1 . Since µ is invariant under
each Pi , the chain rule for entropy gives, for any positive g ∈ C

1 (M ),


Entµ (g) − Entµ (Pi g) = µ Entµi (g) .
p
1
For any h ∈ C (M ) with h ≥ ε, set h̃ :=
Pi (h2 ) ≥ ε. Clearly ∇i h̃ = 0. For j ̸= i and any unit
vector vj ∈ Txj Mj , dierentiating under the integral sign on compact Mi yields


∇j,vj Pi (h2 ) = 2Pi (h ∇j,vj h) − Covµi h2 , ∇j,vj H .
4


Because M is a Riemannian product, |∇i,vi (∇j,vj H)| ≤ κij for every unit vi ∈ Txi Mi . Applying

= µi ∈ LSI(ρi )) to the second term

Cauchy-Schwarz to the rst term and Lemma 2.1 (with ν
gives

∇j,vj h̃ =

q
∇j,vj (Pi (h2 ))
κij p
p
≤ Pi (|∇j h|2 ) +
Pi (|∇i h|2 ).
ρi
2 Pi (h2 )
2

Taking the supremum over unit vj , applying Minkowski's inequality in L (µ), and using µ(Pi (·)) =

−1/2

µ(·), we obtain for the weighted gradient norms aj (h) := ρj

∥∇j h∥L2 (µ) :

aj (h̃) ≤ aj (h) + Bij ai (h) (j ̸= i).
(6)
√
2
Now consider a single sweep g0 := u , gk := Pk gk−1 , hk :=
gk ≥ ε for k = 1, . . . , K . Set
ai (h̃) = 0,

(0)

aj

(k)

:= aj (h0 ), aj

(k)

aj

(i−1)

:= aj (hk ), and bi := ai
(0)

≤ aj +

k
X

Bij bi

. We claim by induction on k ∈ {0, . . . , K} that:

(k)

(j > k),

aj

k
X

≤

i=1

(j ≤ k).

Bij bi

i=j+1
(k+1)

The base case k = 0 is immediate. For k → k + 1, (6) gives ak+1

= 0 (matching the empty sum),

(k)
while for j > k + 1 we add Bk+1,j ak+1 = Bk+1,j bk+1 to the rst bound, and for j ≤ k we add
Bk+1,j bk+1 to the second bound.
Setting k = j − 1 in the rst inequality and k = K in the second yields the componentwise
vector inequalities

0 ≤ b ≤ a(0) + Lb,

0 ≤ a(K) ≤ U b,

(7)

where Lji := Bji 1i<j and Uji := Bji 1j<i (using Bij = Bji ). Since 0 ≤ L, U ≤ B entrywise and

B is symmetric nonnegative, both the ℓ1 → ℓ1 and ℓ∞ → ℓ∞ operator norms of L and U are at
most α. By Schur's test (weighted Cauchy-Schwarz),
p
∥U ∥ℓ2 →ℓ2 ≤ α.
∥L∥ℓ2 →ℓ2 ≤ ∥L∥1→1 ∥L∥∞→∞ ≤ α,
2

(0) ∥

Taking ℓ -norms in (7) gives ∥b∥2 ≤ ∥a

∥b∥2 ≤

1
∥a(0) ∥2 ,
1−α

2 + α∥b∥2 , hence

∥a(K) ∥2 ≤ α∥b∥2 ≤ γ ∥a(0) ∥2 ,

γ :=

α
< 1.
1−α

By the entropy chain rule and LSI(ρi ) for µi , one sweep satises

Entµ (u2 ) − Entµ (Q(u2 )) =

K
X

K
X

µ Entµi (h2i−1 ) ≤ 2
b2i = 2∥b∥22 ≤

i=1

i=1

2
∥a(0) ∥22 .
(1 − α)2

p
Iterating for T ≥ 1 sweeps with ut :=
Qt (u2 ) gives ∥a(ut )∥2 ≤ γ t ∥a(u)∥2 and therefore
T −1

Entµ (u2 ) − Entµ (QT (u2 )) ≤

X
2
γ 2t ∥a(u)∥22
(1 − α)2

(8)

t=0

2
2
≤
∥a(u)∥22 =
∥a(u)∥22 ,
2
2
(1 − α) (1 − γ )
1 − 2α
2 − α2 = 1 − 2α.

using the exact cancellation (1 − α)

− oscM H ∈ (0, 1]. For every i and every x

To pass to T → ∞, let δ := e

−i , the conditional density

of µi (· | x−i ) with respect to dxi is at least δ , and the density of dx with respect to µ is at least

R
δ . Thus for every nonnegative g , (Qg)(x) ≥ δ K M g(y) dy ≥ η µ(g) with η := δ K+1 > 0. Writing
Q(x, ·) = ηµ(·) + (1 − η)R(x, ·) for a probability kernel R gives osc(Qg) ≤ (1 − η) osc(g). Since
µ(QT (u2 )) = µ(u2 ) = 1, we obtain ∥QT (u2 ) − 1∥∞ ≤ (1 − η)T osc(u2 ) → 0, so Entµ (QT (u2 )) → 0
+
as T → ∞. Letting T → ∞ in (8), recalling |∇j u| ≤ |∇j f |, and then letting ε → 0 by dominated
convergence completes the proof.

5


3 Universal All-Group 2D Lattice Gauge LSI
Every compact connected Lie group G equipped with a bi-invariant Riemannian metric has a
nite Haar LSI constant CG := CLS (G) < ∞ (e.g., by Rothaus's theorem [18] since G is compact
connected without boundary and satises a Euclidean-type Sobolev inequality and a positive
spectral gap). Before proving the general lattice theorem, we record an elementary sharp bound
for U(N ) with the Hilbert-Schmidt metric ⟨X, Y ⟩ = Tr(X

† Y ).

Lemma 3.1 (Haar LSI for U(N ) via determinant bration). Equip U(N ) with the bi-invariant
†
Riemannian metric induced by ⟨X, Y ⟩ = Tr(X Y ) on u(N ). Then CLS (U(1)) = 1, and for every
integer N ≥ 2,

1
2
≤ CLS (U(N )) ≤ .
N
N

Proof. For N = 1, U(1) ∼
=S
decompose u(N )

1 has length 2π and sharp constant C

(9)

1
LS (S ) = 1 [20, 9]. For N ≥ 2,

= su(N ) ⊕ RZ orthogonally, where Z := √iN IN has unit norm.

Under the

†
Hilbert-Schmidt metric, the Killing form on su(N ) is B(X, Y ) = −2N Tr(X Y ), so Ric

SU(N ) =
1
N
− 4 B = 2 g , and Bakry-Emery [2] yields CLS (SU(N )) ≤ 2/N .
p
For any smooth f : U(N ) → R and ε > 0, set u :=
f 2 + ε2 . Disintegrate Haar measure on

U(N ) along det : U(N ) → S 1 : writing det U = eiα with α uniform on R/2πZ, the conditional

iα/N A with A ∼ Haar
iα/N A)2 ] 1/2 ≥ ε. Since
law of U given α is e
SU(N ) . Dene g(α) := EA [u(e
u ≥ ε > 0 is smooth on the compact product R/2πZ × SU(N ) and e2πi/N IN ∈ SU(N ) preserves
d
HaarSU(N ) , g is smooth and 2π -periodic. Because dα
(eiα/N A) = √1N (eiα/N A)Z , Cauchy-Schwarz
gives

|g ′ (α)| =

1/2
1/2
EA [u ∂α u]
1
≤ EA [|∂α u|2 ]
=√
EA [|∇Z u|2 ]
.
g(α)
N

Applying the entropy chain rule, CLS (SU(N )) ≤ 2/N on each ber, and CLS (S

1 ) = 1 on the base

gives


 2 

4 
4 
EntU(N ) (u2 ) = Eα EntSU(N ) (u2α ) + EntS 1 (g 2 ) ≤
E |∇su(N ) u|2 + E |∇Z u|2 ≤
E |∇u|2 .
N
N
N
→ 0+ yields CLS (U(N )) ≤ 2/N . √
For the lower bound, test f (U ) := Re(det U ) =
cos α: Var(f ) = 1/2, while |∇f | = |∇Z f | = N | sin α|, so E[|∇f |2 ] = N/2 and CLS (U(N )) ≥
CP (U(N )) ≥ 1/N .
Letting ε

Remark 3.2. Lemma 3.1 provides an elementary determinant-bration proof of CLS (U(N )) ≤ 2/N ,
improving upon the 6/N constant recorded in [15] and lying within a factor of 2 of the exact
spectral gap

CP (U(N )) = 1/N .

To verify

CP (U(N )) = 1/N , recall (e.g., from the Casimir

operator formula for unitary groups; see [12]) that the eigenvalue of −∆U(N ) on the irreducible

P
≥ · · · ≥ µN ) ∈ ZN is N
j=1 µj (µj + N + 1 − 2j).
Splitting a nonzero µ into p positive entries (µ1 ≥ · · · ≥ µp ≥ 1) and r negative entries (bs :=
P
−µN +1−s for s = 1, . . . , r, with b1 ≥ · · · ≥ br ≥ 1), note that kj=1 (N + 1 − 2j) = k(N − k) ≥ 0
for all 1 ≤ k ≤ N . Summation by parts gives
representation with highest weight µ = (µ1

p
X
j=1

µj (µj +N +1−2j) =

p
X

µ2j +

j=1

p−1
X

(µk −µk+1 )k(N −k)+µp p(N −p) ≥ p+p(N −p) = p(N +1−p),

k=1

whenever p ≥ 1, and identically the negative entries contribute at least r(N + 1 − r) whenever

r ≥ 1 (since 2(N + 1 − s) − N − 1 = N + 1 − 2s). As (p − 1)(N − p) ≥ 0 for 1 ≤ p ≤ N ,
the eigenvalue is at least p(N + 1 − p) + r(N + 1 − r) ≥ N , attained by the fundamental and
determinant representations.

6


We next recall the convolution contraction of a single-plaquette density, generalized from [17,

: G → R. Write w(g) := zV−1 eV (g)
V (h) dh. Since
− osc V ≤ w(g) ≤ eosc V . Set r :=
where zV :=
Ge
G w(h) dh = 1, we have e
1 − osc V
1 − osc V
∈ (0, 1) and v := (w − 2 e
)/r, which is a probability density.
1 − 2e

Lemmas 2.1 and 2.2, p. 2] to arbitrary C

R

2 class potentials V

R

∗k for the k -fold
Lemma 3.3 (Generic convolution
contraction). For every integer k ≥ 1, write w

R

convolution (f ∗ g)(x) =

∥ Hess V ∥∞ . Then

G f (y)g(y

−1 x) dy , and set M

V

:= eosc V max 1, ∥∇V ∥∞ , ∥∇V ∥2∞ +


max ∥w∗k − 1∥∞ , ∥∇w∗k ∥∞ , ∥ Hess w∗k ∥∞ ≤ MV rk−1 .
Moreover, whenever ε̄k := MV r

(10)

k−1 ≤ 1/3, the function ψ := log w ∗k satises
k

osc ψk ≤ log 2,

∥∇ψk ∥∞ ≤

3
ε̄k ,
2

∥ Hess ψk ∥∞ ≤

and the same bounds hold with ε̄k replaced by εk := max{∥w

9
ε̄k ,
4

(11)

∗k − 1∥ , ∥∇w ∗k ∥ , ∥ Hess w ∗k ∥ }
∞
∞
∞

whenever εk ≤ 1/3.
Proof. Because w = (1 − r) + rv and 1 ∗ g = 1, induction gives w
∗k
k−1
∗(k−1)

∗k − 1 = r(w ∗(k−1) − 1) ∗ v ,

− 1 = r (w − 1) ∗ v
for all k ≥ 1. For any left-invariant vector eld X ∈ g
R
−1
−1 x gives (f ∗ v)(x) =
with ∥X∥ = 1, the change of variable z = y
G v(z)f (xz ) dz . Because
R
−1
−1
−1
f is a class function, f (xz ) = f (z x), so (f ∗ v)(x) = R G v(z)f (z x) dz and left-invariant
−1
dierentiation commutes with convolution: ∇X (f ∗ v)(x) =
G v(z)(∇X f )(z x) dz and Hess(f ∗
R
v)(x)(X, X) = G v(z) Hess f (z −1 x)(X, X) dz . Since v is a probability density, ∥∇(f ∗ v)∥∞ ≤
∥∇f ∥∞ and ∥ Hess(f ∗v)∥∞ ≤ ∥ Hess f ∥∞ . Dierentiating w = zV−1 eV gives |∇X w| = w|∇X V | and
| Hess w(X, X)| = |∇X ∇X w| ≤ w(|∇X V |2 + | Hess V (X, X)|), while |w − 1| ≤ eosc V − 1 < eosc V ,
hence w

establishing (10).

2
∗k ≤ 4 , so osc ψ ≤
k
3 ≤ w
3
9 2
3
2
+ ∥∇ψk ∥∞ ≤ 2 εk + 4 εk ≤ 94 εk

If εk ≤ 1/3 (and in particular if ε̄k ≤ 1/3, since εk ≤ ε̄k ), then

4/3
log 2/3
= log 2, ∥∇ψk ∥∞ ≤ 32 εk , and ∥ Hess ψk ∥∞ ≤
(since εk ≤ 1/3).

∥ Hess w∗k ∥∞
2/3

We now assemble the two-scale axial-tree block disintegration (Figure 1) and apply Theo-

∈ g, ∥X∥ = ∥Y ∥ = 1} denote
2 for su(N ) and u(N ) under the

rem 2.2 to the coarse marginal law. Let cg := sup{∥[X, Y ]∥ : X, Y
the Lie-bracket constant of g (cg

= 0 if G is abelian; cg ≤

√

Hilbert-Schmidt norm; cg < ∞ for every compact Lie group).

Lemma 3.4 (Self-contained boustrophedon axial-tree integration). Let G be any compact Lie
: G → [0, ∞) be any bounded measurable
= k1 k2 plaquettes) equipped with the
boustrophedon snake spanning tree TB over its plaquette centers (Figure 1). Let IB be the set
of nB − 1 edges crossed by TB , let SB be the remaining (k1 + 1)(k2 + 1) edges in B , and write
U = (xB , sB ) with xB ∈ GIB and sB ∈ GSB . Then for every sB ∈ GSB ,
Z
Y

w(Up ) dxB = w∗nB W∂B (sB ) ,
(12)
group with normalized Haar measure dg , and let w
class function.

Let B be a k1 × k2 rectangular block (nB

GIB p⊂B

where W∂B (sB ) is the counter-clockwise holonomy word around the outer perimeter ∂B (independent of every interior edge in SB \ ∂B ).
Proof. First note that if f, g : G → R are bounded measurable class functions, then their convoR
−1
lution (f ∗ g)(z) =
G f (y)g(y z) dy is again a class function: for anyR h ∈ G, substituting u =
−1
hyh and using bi-invariance of Haar measure gives (f ∗ g)(h−1 zh) = G f (h−1 uh)g(u−1 z) du =

7


axial (snake) spanning tree (nB = k1 k2 plaquettes)
integrated links IB (|IB | = k1 k2 − 1)
conditioned links SB (|SB | = (k1 + 1)(k2 + 1))
Figure 1: Axial (boustrophedon snake) spanning tree on a k1 ×k2 block (k1 = k2 = 3). Integrating
the k1 k2 − 1 dashed edges in IB yields the exact convolution w

∗nB (W

∂B (s)) depending only on the

perimeter word ∂B , while the exact number of remaining edges in SB is (k1 + 1)(k2 + 1) (interior
blue edges cancel in pairs in W∂B (s)).

(f ∗ g)(z). Moreover, for any a, b ∈ G, substituting y = xa (right-invariance of dx) and using
conjugation invariance of g yields the gluing identity

Z

f (xa) g(x−1 b) dx =

Z

f (y) g(ay −1 b) dy =

f (y) g(y −1 ba) dy = (f ∗ g)(ba).

(13)

G

G

G

Z

Order the nB = k1 k2 plaquettes along the boustrophedon snake path as p

(1) , . . . , p(nB ) : row 0

from (0, 0) to (k1 − 1, 0), row 1 from (k1 − 1, 1) to (0, 1), row 2 from (0, 2) to (k1 − 1, 2), and so

Sj

(ℓ)
ℓ=1 p , let Ij ⊂ IB be the j − 1 tree edges joining consecutive
(1)
(j)
plaquettes among p
, . . . , p , and let W∂Rj be the counter-clockwise boundary holonomy word
±1
±1
of Rj (a product of link variables se and unintegrated tree variables xe ). We prove by induction

on. For 1 ≤ j ≤ nB , let Rj :=

on j that

Z

j
Y

GIj ℓ=1


w(Up(ℓ) ) dxIj = w∗j W∂Rj .

= 1 is immediate (I1 = ∅, W∂R1 = Up(1) ). For j ≥ 2, let e0 be the unique
(j) from p(j−1) , and write x := U
−1 if needed, which
tree edge separating p
e0 (replacing x by x
(j)
preserves dx by unimodularity of compact G). Since p
shares no other edge in Ij with Rj−1 ,
the variable x appears in no other factor of the integrand, and the counter-clockwise boundary
(j) and R
walks of p
j−1 traverse e0 in opposite directions. Using conjugation invariance of w and
−1
∗(j−1)
−1 leads W
w
to cyclically rotate both words so that x leads Wp(j) = xa and x
∂Rj−1 = x b,
The base case j

equation (13) yields

Z

w(xa) w∗(j−1) (x−1 b) dx = w∗j (ba).

G
(j) lies in row 0 or is the rst plaquette of a new row (the turn step), it shares only e with
If p
0
Rj−1 , so ba is directly the simple counter-clockwise boundary word W∂Rj . Otherwise, p(j) lies
(j−1) and one horizontal uncrossed
in row r ≥ 1 and shares both the vertical tree edge e0 with p
(j)
edge es ∈ SB \ ∂B with the plaquette directly below it in row r − 1 ⊂ Rj−1 . In either case, p
meets Rj−1 along a two-edge arc (e0 , es ) around one corner vertex (with opposite orientations on

−1 adjacently in ba (explicitly, for odd r moving

both edges), so cyclic rotation places ses and se

s

−1 (s−1 · rest); for even r moving right with dummy
es
−1 (rest·s−1 )). They cancel identically
variable inverted, Wp(j) = x(ses ·right·top) and W∂Rj−1 = x
es
∗j by conjugation invariance (rotating the trailing s
inside the class function w
es around to meet
−1 in the odd-row case, and directly in the even-row case), leaving the exact simple
the leading se
s
left, Wp(j) = x(top · left · ses ) and W∂Rj−1 = x

counter-clockwise boundary word W∂Rj . Setting j = nB gives (12).

Theorem 3.5 (Universal all-group, all-action 2D lattice gauge LSI). Let G be any compact conCG :=
CLS (G) < ∞, and Lie-bracket constant cg . (By monotonicity, both (14) and (15) remain valid if
nected Lie group equipped with a bi-invariant Riemannian metric, Haar LSI constant

8


CG is replaced by any nite upper bound on CLS (G).) Let V ∈ C 2 (G) be any class function, and
−1 V (g)
2
let w(g) = zV e
. Then there exists an integer m ≥ 1 such that for all k ≥ m ,


1
1
,
(14)
εk := max ∥w∗k − 1∥∞ , ∥∇w∗k ∥∞ , ∥ Hess w∗k ∥∞ ≤ min ,
3 192 CG (3 + cg ) m
and for any such m ≥ 1 and every integer L ≥ 1, the measure µL,V in (1) satises

n
o
CLS (µL,V ) ≤ max 16 CG , K 1+1024 CG m2 ∥∇V ∥2∞ ,


K := CG exp (2m−1)2 osc V . (15)

supL≥1 CLS (µL,V ) < ∞ holds for G = U(1) ∼
= SO(2), U(N ) (N ≥ 1), SU(N )
(N ≥ 2), SO(N ) (N ≥ 2), Sp(N ), Spin(N ), all exceptional compact Lie groups, and all nite
In particular,

products thereof.
Proof. Existence of m follows immediately from Lemma 3.3, since r
−1

m2 −1 decays faster than any

3
(here 192 = 4 · 48, combining the factor 4 from α ≤ 1/4 with 48 = 4 · 2 · 8 ·
4 from
−1
3
ρ0 = 4CG , two blocks, PB − 1 < 8m, and the Hessian prefactor 4 ).

P
2
2
Case 1: L < 2m. The torus ΛL has L ≤ (2m − 1) plaquettes, so osc
p V (Up ) ≤
power of m

+

Haar(G)|EL | has LSI constant CG , so the Holley-Stroock
perturbation criterion [14] directly gives CLS (µL,V ) ≤ K , which is bounded by (15).
Case 2: L ≥ 2m. Write L = qm + r with q := ⌊L/m⌋ − 1 ≥ 1 and r := L − qm ∈ [m, 2m − 1].
Pave ΛL into rectangular blocks B whose side lengths (k1 , k2 ) each belong to {m, r} ⊂ [m, 2m−1].

(2m − 1)2 osc V .

By tensorization,

Then every block satises

m2 ≤ nB := k1 k2 ≤ (2m − 1)2 ,

PB := 2(k1 + k2 ) ≤ 8m − 4,

and since k1 , k2 ≤ 2m − 1 < L, the boundary ∂B is a simple closed curve on ΛL . Choosing an
axial spanning tree over the centers of the plaquettes in each block B (Figure 1), let IB be the set
of k1 k2 − 1 edges crossed by the tree and SB the remaining edges in B . Since a k1 × k2 block has

(k1 + 1)k2 + k1 (k2 + 1) = 2k1 k2 + k1 + k2 edges in total, we have the exact count
|SB | = (2k1 k2 + k1 + k2 ) − (k1 k2 − 1) = (k1 + 1)(k2 + 1) ≤ (2m)2 = 4m2 .
+
s) with x ∈ GI and s ∈ GS . By Lemma 3.4,
B IB and S := EL \ I , and write U R= (x,Q
I
∗nB (W
integrating out xB ∈ G B in each block yields
∂B (s)), where all
p⊂B w(Up ) dxB = w
GIB
Put I :=

S

interior edges in SB \ ∂B cancel in adjacent inverse pairs. Thus µL,V (ds, dx) = µ̄(ds) νs (dx) where

µ̄(ds) =

1 −H̄(s)
e
ds,
Z̄

H̄(s) := −

X

ψnB (W∂B (s)),

νs (dx) =

B

O

νB,s (dxB ),

B

∗k and ν
∗nB (W
−1
B,s (dxB ) = w
∂B (s))
p⊂B w(Up ) dxB .
Step 1: Marginal LSI via Theorem 2.2. Any edge e ∈ S belongs to the boundary ∂B of at

Q

with ψk = log w

most two blocks (and appears at most once in each simple boundary word W∂B ). By Lemma 3.3

≤ log 2 for every block B . Hence oscse H̄ ≤ 2 log 2, so by Holley-Stroock [14]
applied to Haar(G), every single-site conditional law µ̄e (· | s−e ) satises LSI(ρ0 ) with
and (14), osc ψnB

ρ0 :=

1
.
4CG
−1

(Note that interior edges e ∈ SB \ ∂B do not appear in H̄ at all and satisfy LSI(CG

) with zero

mixed derivatives.)
To bound the mixed Hessian ∇e,X ∇e′ ,Y H̄B for distinct edges

e, e′ ∈ ∂B (ordered so that

e precedes e′ in the cyclic boundary word; otherwise swap the two exponentials, which only
ips the sign of the Lie bracket and leaves the bound unchanged) and unit left-invariant vectors

9


X, Y ∈ g, write the boundary word in cyclic order with signs ϵℓ ∈ {+1, −1} and vary Ue 7→ Ue eτ X ,
Ue′ 7→ Ue′ eσY :
W∂B (τ, σ) = W∂B (0, 0) eτ Z1 eσZ2 ,
∈ g are Ad-conjugates of ϵe X, ϵe′ Y (so ∥Z1 ∥ = ∥Z2 ∥ = 1 by bi-invariance of the
τ Z1 eσZ2 = exp(τ Z + σZ +
1
2
τσ
[Z
,
Z
]
+
O(|τ
σ|(|τ
|
+
|σ|)))
, so dierentiating −ψnB (W∂B (τ, σ)) at τ = σ = 0 yields
1
2
2

where Z1 , Z2

metric). By the Baker-Campbell-Hausdor formula [12, Chapter 5], e

1
∇e,X ∇e′ ,Y H̄B (s) = Hess ψnB (W∂B )(Z1 , Z2 ) + ⟨∇ψnB (W∂B ), [Z1 , Z2 ]⟩
2
cg
≤ ∥ Hess ψnB ∥∞ + ∥∇ψnB ∥∞ .
2

3c
g
3
9
∗
∗
∗
By (11), this is at most
4 + 4 εm = 4 (3 + cg )εm , where εm := supk≥m2 εk . Summing over
the at most two blocks B containing e (which also covers the case q = 1 where two blocks share
two opposite sides), each block contributes at most PB − 1 ≤ 8m − 5 other boundary edges
e′ ∈ ∂B \ {e}. Therefore
α=

X
1
3
1
max
κe,e′ ≤ 4CG · 2(8m − 5) · (3 + cg )ε∗m ≤ 48 CG (3 + cg ) m ε∗m ≤ ,
ρ0 e∈S ′
4
4
e ̸=e

by (14). Theorem 2.2 yields ρmarg ≥ ρ0 (1 − 2α) ≥

Entµ̄ (f 2 ) ≤ 16 CG

1
8CG , i.e.,

X


µ̄ |∇e f |2 .

(16)

e∈S
2
Step 2: Conditional LSI and entropy chain rule. Each block B has nB ≤ (2m − 1) plaquettes,

P
2
so oscxB
p⊂B V (Up ) ≤ (2m−1) osc V . By Holley-Stroock [14] and tensorization across blocks,

Entνs (F 2 ) ≤ 2K

X

νs (|∇i F |2 ),

VarνB,s (F ) ≤ K

i∈I

X

νB,s (|∇i F |2 ).

(17)

i∈IB

p
E+
For any smooth F : G L → R and η > 0, dene Gη (s) :=
νs (F 2 ) + η . For P
each e ∈ S ,
let R be the union of the (at most two) blocks containing e and set HR := −
p⊂R V (Up ),
2
so ∥∇e HR ∥∞ ≤ 2∥∇V ∥∞ (since each edge lies in two plaquettes). Dierentiating νs (F ) and
factoring νs = νRc ,s ⊗ νR,s gives


∇e νs (F 2 ) = νs (∇e (F 2 )) − νRc ,s CovνR,s (F 2 , ∇e HR ) .
Writing mR := νR,s (F ) and hR := ∇e HR , Cauchy-Schwarz yields


CovνR,s (F 2 , hR ) = νR,s (F − mR )(F + mR )(hR − νR,s (hR ))
1/2
≤ 2∥hR ∥∞ VarνR,s (F )1/2 νR,s (F + mR )2
≤ 4∥hR ∥∞ VarνR,s (F )1/2 νR,s (F 2 )1/2 ,
2

2

since νR,s ((F + mR ) ) = VarνR,s (F ) + 4mR ≤ 4νR,s (F

2 ). Using the tensorized Poincaré bound

2
i∈IR νR,s (|∇i F | ) across the at most two blocks in R and applying Cauchy-

P

VarνR,s (F ) ≤ K
Schwarz over νRc ,s , we divide by 2Gη and square to obtain

|∇e Gη |2 ≤ 2νs (|∇e F |2 ) + 8K∥∇e HR ∥2∞ νs (|∇IR F |2 ) ≤ 2νs (|∇e F |2 ) + 32K∥∇V ∥2∞ νs (|∇IR F |2 ).
When summing over e ∈ S , each interior edge i ∈ IB appears in IR exactly once for each e ∈ SB .

2

Using the exact bound |SB | = (k1 + 1)(k2 + 1) ≤ 4m , we obtain

X
e∈S

|∇e Gη |2 ≤ 2

X

νs (|∇e F |2 ) + 128 K m2 ∥∇V ∥2∞

e∈S

X
i∈I

10

νs (|∇i F |2 ).


Letting η → 0

+ and applying the entropy chain rule Ent

together with (16) (extended to C

µL,V (F

2 ) = µ̄(Ent

νs (F

2 )) + Ent

µ̄ (νs (F

2 ))

1 functions by the density remark in Section 1, since G ∈ C 1
η

2
when V ∈ C ) and (17) gives

EntµL,V (F 2 ) ≤ 32 CG

X

µL,V (|∇e F |2 )

e∈S

+ 2K 1 + 1024 CG m2 ∥∇V ∥2∞

X

µL,V (|∇i F |2 ),

i∈I
establishing (15).

Remark 3.6 (Connectedness and non-connected groups). Connectedness of G is necessary: if G
is disconnected (e.g.,

G = O(N )), any non-constant function depending only on the discrete
2 ) > 0, so C
LS = ∞ even at

component det Up ∈ {±1} satises ∇F = 0 identically while Entµ (F

β = 0.
Remark 3.7 (Exact edge count on axial-tree blocks). In [17, Section 6, p. 10, between (6.4) and
(6.7)], the authors write verbatim

X

|∇e Gη |2 ≤ 2

X

νs (|∇e F |2 ) + 32Kt2 (n + 1)

νs (|∇i F |2 ),

i∈I

e∈S

e∈S

X

where the n + 1 arises from the fact that each ∇i F term shows up once for each e ∈ S in the
same block as i. Counting all edges of a k1 × k2 block minus the k1 k2 − 1 tree edges gives the
exact multiplicity |SB | = (k1 + 1)(k2 + 1) (which equals n + 2m + 1 for k1 = k2 = m, strictly
exceeding n + 1 because every perimeter edge shared with a neighboring block also couples into

∇e HR ; for remainder blocks with side lengths in [m, 2m − 1], |SB | ≤ 4m2 ). Thus the literal n + 1
multiplicity is smaller than the exact total |SB | = (k1 + 1)(k2 + 1), though replacing n + 1 by
n + 2m + 1 (or 4m2 ) leaves the asymptotic scaling CKt2 n in [17, eq. (6.7)] unchanged (modifying
2
only the numerical constant C ). Theorem 3.5 uses the exact bound |SB | ≤ 4m throughout.

4 Single-Exponential Coupling Bounds
We now show that exact harmonic analysis on G improves the upper bound on CLS from double-

2t )) to single-exponential in a polynomial of β (exp(C (1 + |β|)2 log(2 +
j

exponential in β (exp(cte

|β|)), which we abbreviate as single-exponential in contrast to the double-exponential minorization bound of [17]). We rst include a short self-contained proof of a classical-type upper bound
for modied Bessel ratios; note that Riccati comparison is classical (Amos [1]), and Amos's
sharper upper bound Ij (β)/Ij−1 (β)

q

< β/ j − 12 +

q

β 2 + (j − 12 )2 strictly implies (18) since

β 2 + (j − 21 )2 > β .

Lemma 4.1 (Elementary Riccati upper bound for modied Bessel ratios; cf. [1]). For every
integer j ≥ 1 and every real β > 0, the modied Bessel functions Ij (β) satisfy

Ij (β)
β
<
.
Ij−1 (β)
β + j − 12

(18)

Consequently, for every integer k ≥ 1 and every β > 0,


Ik (β)
k2
.
< exp −
I0 (β)
2β + 2k − 1

11

(19)


1
Proof. Fix j ≥ 1 and set rj (β) := Ij (β)/Ij−1 (β) and fj (β) := β/(β + j − 2 ) for β > 0. From the
j−1
j
′
′
standard Bessel derivative identities Ij = Ij−1 − Ij and Ij−1 = Ij +
β
β Ij−1 , the quotient rule
yields the exact Riccati equation

rj′ (β) = 1 −

2j − 1
rj (β) − rj (β)2 .
β

Writing jm := 2j − 1 and d := 2β + jm = 2(β + j −

1
2 ), direct algebraic expansion gives


2j − 1
d2 − 2jm d − 4β 2 − 2jm
4j 2 − 1
2
1−
fj (β) − fj (β) − fj′ (β) =
=
−
<0
β
d2
d2

(20)

2 − 2j d − 4β 2 − 2j = −(4j 2 − 1)
m
m

for all β > 0. (The cleared-denominator polynomial identity d

is checked over Z in Lean 4, and since two polynomials agreeing on Z agree identically on R, the
identity holds over R.)

+

ν

As β → 0 , the power series Iν (β) = (β/2)

(β/2)2m
β
3
m≥0 m!(m+ν)! yields rj (β) = 2j + O(β ) while

P

β
+ O(β 2 ). Since 2j − 1 < 4j for all j ≥ 1, there exists δ > 0 such that rj (β) < fj (β)
fj (β) = j−1/2
on (0, δ). If the set {β > 0 : rj (β) ≥ fj (β)} were nonempty, its inmum β∗ > 0 would satisfy
rj (β∗ ) = fj (β∗ ) and rj′ (β∗ ) ≥ fj′ (β∗ ), contradicting (20). This proves (18).
−x yields
Multiplying (18) over j = 1, . . . , k and using 1 − x ≤ e


!


k
k
X
j − 12
j − 21
k2
Ik (β) Y


<
1−
≤ exp −
= exp −
,
I0 (β)
2β + 2k − 1
β + j − 12
β + k − 21
j=1

since

j=1

Pk

2
j=1 (2j − 1) = k .

Theorem 4.2 (Single-exponential coupling bounds). For every coupling parameter β , the following explicit volume-uniform bounds hold:
iθ
1.
U(1)
(V (e ) = β cos θ , β ∈ R):

2D

Wilson action

U(1) 

sup CLS µL,β


≤ exp 1400(1 + |β|)2 log(2 + |β|) .

(21)

L≥1

2
n/(4(1+|β|)) ≥ 18432 m suces in
In particular, taking m ≥ 1 with n := m ≥ 4(1 + |β|) and e
Theorem 3.5.
2.

t∆/2 convention, β = 1/t > 0, w HK (θ) = 1 +
2D
t
P U(1) Villain / heat-kernel action (e

2

∞
−tk2 /2 cos(kθ)):
k=1 e

U(1),HK 

sup CLS µL,1/β


≤ exp 2000(1 + β)2 log(2 + β) .

(22)

L≥1

In particular, taking m ≥ 1 with n := m
3.

2 ≥ 2β and en/(2β) ≥ 9216 m suces in Theorem 3.5.

2D SU(2) heat-kernel action (et∆ normalization, pt (θ) =

P∞

j=0 (j + 1)e

−tj(j+2)/2 χ (θ),
j

β = 1/t > 0, Hilbert-Schmidt metric):
SU(2),HK 

sup CLS µL,1/β


≤ exp 3400(1 + β)2 log(2 + β) .

(23)

L≥1

2
3n/(2β) ≥ 27648 m suces in TheoIn particular, taking m ≥ 1 with n := m ≥ 2β and e
rem 3.5.

12


Proof. We rst note an elementary geometric-series majorant: for every s ≥ 1,

∞
X

k 2 e−sk =

k=1
because e > 19/7 gives 1 − e

e−s (1 + e−s )
2e−s
≤
< 8e−s ,
(1 − e−s )3
(1 − e−1 )3

−1 > 12/19, and 4 · 123 = 6912 > 6859 = 193 yields 2/(1 − e−1 )3 < 8.

(1) U(1) Wilson. Here G = U(1), so CG = 1, cg = 0, osc V

= 2|β|, ∥∇V ∥∞ = |β|, and the

threshold (14) reads εk ≤ min{1/3, 1/(576m)}. For β = 0, Haar tensorization gives CLS (µL,0 ) = 1

∗k

directly. For β ̸= 0, write b := |β|. Because w−β (θ) = wβ (θ + π), the Fourier coecients of wβ

d
∗k

k for all j ∈ Z. Dierentiating term-by-term gives

satisfy |wβ (j)| = (I|j| (b)/I0 (b))

εk ≤ 2

∞
X

j

2


j=1

Ij (b)
I0 (b)

k
≤2

∞
X
j=1


j exp −
2

kj 2
2b + 2j − 1


by Lemma 4.1. Splitting at j ≤ b (where 2b + 2j − 1 ≤ 4b ≤ 4(1 + b) and j

,
2 ≥ j ) and j > b (where

2b + 2j − 1 < 4j , hence j 2 /(2b + 2j − 1) > j/4 ≥ j/(4(1 + b))) yields, for every k ≥ 4(1 + b),
εk ≤ 2

∞
X

2 −kj/(4(1+b))

j e

j=1

+2

∞
X

j 2 e−kj/4 ≤ 32 e−k/(4(1+b)) .

j=1
2 ≥ 4(1 + b) and en/(4(1+b)) ≥ 32 · 576 m = 18432 m guarantees

Choosing m ≥ 1 with n = m

εk ≤ 1/(576m) < 1/3 for all k ≥ m2 .
√
To deduce (21), set X := 4(1 + b)(13 + log(2 + b)) and m := ⌈ X⌉. Using the elementary
√
2
inequality ( X + 1) ≤ 2X + 2 together with log(2 + b) ≤ 1 + b (for all b ≥ 0), we obtain
n = m2 ≤ 2X + 2 ≤ 8(1 + b)(14 + b) + 2 ≤ 114(1 + b)2 < 144(1 + b)2 ,
13 (2 + b) ≤ en/(4(1+b)) (since e13 >

so m < 12(1 + b) < 12(2 + b) and 18432 m < 221184(2 + b) < e

442413 > 221184). Also n ≥ X > 4(1 + b). Substituting into (15) and using 1 ≤ log(2 + b)/ log 2
gives

(2m − 1)2 · 2b < 8nb ≤ 8(1 + b)(2X + 2) = 16(1 + b) + 64(1 + b)2 (13 + log(2 + b)),

2
2
which is bounded by 16/ log 2 + 64(13/ log 2 + 1) (1 + b) log(2 + b) < 1289(1 + b) log(2 + b),
2 2
2
while log(1 + 1024m b ) ≤ log(147457) + 4 log(2 + b) ≤ (12/ log 2 + 4)(1 + b) log(2 + b) <
2
22(1 + b) log(2 + b). Since 1289 + 22 = 1311 < 1400 and log 16 < 1400 log 2, (21) holds for all
β ∈ R.
HK ∗k = w HK , for all
(2) U(1) Villain / heat-kernel. By the exact semigroup property (wt )
kt
k ≥ 2/t = 2β ,
∞
∞
X
X
2 −ktj 2 /2
εk ≤ 2
j e
≤2
j 2 e−ktj/2 ≤ 16 e−kt/2 .
j=1
Thus n = m

j=1

2 ≥ 2β and en/(2β) ≥ 16 · 576 m = 9216 m guarantee (14). For the oscillation of

log wtHK , Poisson summation gives
r
wtHK (θ) =

2π X −(θ+2πr)2 /(2t)
.
e
t

(24)

r∈Z

−tj 2 /2 ≤ 2e−2 < 1 , so w HK ∈ [ 2 , 4 ] and osc log w HK ≤
t
t
j=1 e
3
1−e−2
p 3 3 2
log 2. If 0 < t ≤ 4, keeping only r = 0 in (24) gives wtHK (θ) ≥ 2π/t e−π /(2t) on [−π, π],
HK
while at the global maximum θ = 0 (all Fourier coecients are positive) we have wt (0) ≤
If t > 4, the Fourier series gives 2

P∞

13


−2π 2 /t

2π/t 1 + 2e −2π2 /t
1−e
β > 0.
p


≤2

p
2
2
2π/t since e−π /2 < 0.008. Thus osc log wtHK ≤ π2 β + log 2 for all
P∞

−2j =
j=1 je
< 21 , so ∥∇ log wtHK ∥∞ ≤ 3/4 < 2. When 0 < t ≤ 4, dierentiate (24): ∂θ log wtHK (θ) =
P
−(θ+2πr)2 /(2t) . Assuming by symmetry θ ∈ [0, π], the terms
− r∈Z pr (θ) θ+2πr
with pr (θ) ∝ e
t
r = 0, −1 satisfy |θ + 2πr| ≤ 2π , contributing at most 2π/t. For r = 1, (θ + 2π)2 − θ2 ≥ 4π 2 , so
HK ∥

For the gradient ∥∇ log wt

HK ≥ 2/3 and |∂ w HK | ≤ 2
∞ : when t > 4, wt
θ t

2e−2
(1−e−2 )2

2

−2π /t ≤ 3 < 0.6 (using max
−u = e−1 ). For |r| ≥ 2, (θ + 2πr)2 − θ 2 ≥
p1 (θ) θ+2π
≤ 3π
u>0 ue
t
t e
2πe
4π 2 |r|(|r|
1) ≥ 4π 2 (|r| − 1)Pand |θ + 2πr| ≤ (2|r| + 1)π ≤ 5(|r| − 1)π , contributing at most
P∞ − −1
2
∞
5
−(π 2 /2−1)(q−1) < 0.7 (using q ≤ eq−1 and t ≤ 4). Hence
10π q=1 qt e−2π q/t ≤ πe
q=1 e
∥∇ log wtHK ∥∞ ≤ 2πβ + 2 for all β > 0.
√
2
To deduce (22), set X1 := 2 max(1, β)(12 + log(2 + β)) and m := ⌈ X1 ⌉. Then n = m ≥
√
X1 ≥ 2β and, since ( X1 + 1)2 ≤ 2X1 + 2 ≤ 4(1 + β)(13 + log(2 + β)) ≤ 56(1 + β)2 < 64(1 + β)2 ,
12
n/(2β) . Using osc log w HK ≤
we have m < 8(2 + β) and 9216 m < 73728(2 + β) < e (2 + β) ≤ e
t
2
π
HK
β
+
log
2
<
6(1
+
β)
and ∥∇ log wt ∥∞ ≤ 2πβ + 2 < 7(1 + β), (15) gives
2

(2m − 1)2 osc log wtHK < 24n(1 + β) ≤ 96(1 + β)2 (13 + log(2 + β)) < 1898(1 + β)2 log(2 + β),
and log(1 + 1024m

2 · 49(1 + β)2 ) ≤ log(1 + 3.3 × 106 (1 + β)4 ) ≤ (16/ log 2 + 4)(1 + β)2 log(2 + β) <

28(1 + β)2 log(2 + β). Since 1898 + 28 = 1926 < 2000 and log 16 < 2000 log 2, (22) follows for all
β > 0.
3 has Ric
(3) SU(2) heat-kernel. Under the Hilbert-Schmidt metric, SU(2) ∼
= S√
SU(2) = g (so
2
CLS (SU(2)) ≤ 1 by Bakry-Emery [2]; by monotonicity in Theorem 3.5 we use the upper bound
√
CG ≤ 1), cg = 2 < 3/2, and Laplace-Beltrami eigenvalues − j(j+2)
on the (j + 1)-dimensional
2
irreducible representation ρj (j ≥ 0). The threshold (14) is implied by 4 · 48 · (3 + 3/2) m εk =
P
864 m εk ≤ 1. By Ad-invariance, the Casimir operator satises 3a=1 ∥dρj (Xa )∥2F = dj λj with
2
dj = j + 1 and λj = j(j + 2)/2, so for p
any unit X ∈ su(2) we have ∥dρj (X)∥F = dj λj /3. Thus
p
|χj | ≤ dj , |∇X χj | = | Tr(ρj dρj (X))| ≤ dj ∥dρj (X)∥F = dj λj /3 ≤ d2j , and | Hess χj (X, X)| =
| Tr(ρj dρj (X)2 )| ≤ ∥dρj (X)∥2F = dj λj /3 ≤ d3j . By the semigroup property p∗k
t = pkt and j(j+2) ≥
3j (j ≥ 1),
∞
∞
X
X
εk ≤
(j + 1)4 e−ktj(j+2)/2 ≤
16 · 6j−1 e−3ktj/2 ≤ 32 e−3kt/2
j=1

j=1

4
j−1 for all j ≥ 1, formally veried in Lean 4, and 6e−3 < 1/2).
for all kt ≥ 2 (using (j + 1) ≤ 16 · 6
2 ≥ 2β and e3n/(2β) ≥ 32 · 864 m = 27648 m ensures (14).

Choosing n = m

By Poisson summation on pt (θ) =

et/2 P
−tr2 /2 sin(rθ),
r∈Z re
2 sin θ

√
et/2 2π X
2
pt (θ) = 3/2
(θ + 2πr) e−(θ+2πr) /(2t) .
2t sin θ r∈Z

(25)

We prove rigorously that for all t > 0,

osc log pt ≤

π2
+ log 2,
2t

pt/2 (I)
≤ 4,
pt (I)

First, since all spectral coecients (j + 1)e

∥∇ log pt ∥∞ ≤

2π
+ 2.
t

(26)

−tj(j+2)/2 are positive and |χ (θ)| ≤ χ (0) = j + 1, the
j
j

maximum of pt is attained at θ = 0.

3
Oscillation bound. For t ∈ [ 2 , 4], split the spectral sum into j = 1 and j ≥ 2: since j(j+2) ≥ 4j
2
j−2

and (j + 1)

∞
X
j=1

≤9·2

for all j ≥ 2, we have

2 −tj(j+2)/2

(j + 1) e

≤ 4e

−9/4

+

∞
X

9 · 2j−2 e−3j = 4e−9/4 +

j=2

14

9e−6
< 0.45,
1 − 2e−3


π2
π2
8 + log 2 ≤ 2t + log 2. For t ≥ 4,
−6 + 9e−16 < 1 , so p (θ) ∈ [ 2 , 4 ] and osc log p ≤ log 2 < π 2 + log 2. For
the same bound gives 4e
t
t
3
3 3
2t
1−2e−8
0 < t ≤ 23 , evaluating (25) at θ = 0 gives
so pt (θ) ∈ [0.55, 1.45] and osc log pt ≤ log(1.45/0.55) < 0.98 <

!
√
√

∞ 
X
4π 2 r2
et/2 2π
et/2 2π
−2π 2 r2 /t
1+2
1−
e
≤
,
pt (0) =
3/2
t
2t3/2
2t
r=1

(27)

2

because every r ≥ 1 summand is strictly negative for t < 2π . To lower-bound the sum St (θ) :=
P
θ+2πr −(θ+2πr)2 /(2t)
3
for all θ ∈ [0, π] and 0 < t ≤ , split at θ = π/2:
r∈Z sin θ e
2
 For θ ∈ [π/2,P
π], write ϑ := π − θ ∈ [0, π/2] and pair r = ℓ with r = −(ℓ + 1) (ℓ ≥ 0), obtaining
St (π − ϑ) = ∞
ℓ=0 Aℓ (ϑ) with αℓ := (2ℓ + 1)π , uℓ := αℓ ϑ/t, and
 2

−(α2ℓ +ϑ2 )/(2t) ϑ cosh uℓ αℓ tanh uℓ
Aℓ (ϑ) := 2e
−1 .
sin ϑ
t
uℓ
Since u 7→ (tanh u)/u is strictly decreasing on (0, ∞) and uℓ ≤ αℓ π/t, for every ℓ ≥ 1 we have

α2ℓ tanh uℓ
≥ (2ℓ + 1) tanh((2ℓ + 1)π 2 /t) ≥ 3 tanh(2π 2 ) > 2 > 1, so Aℓ (ϑ) > 0 for all ℓ ≥ 1. For
t
uℓ
2
2
u0
− 1 ≥ 2π3 tanh 1 − 1 > 21 (since tanh 1 > 3/4); if u0 ≥ 1 then
ℓ = 0, if u0 ≤ 1 then πt tanh
u0
ϑ ≤ π/2 gives πϑ tanh u0 − 1 ≥ 2 tanh 1 − 1 > 12 . Using ϑ/ sin ϑ ≥ 1 and cosh u0 ≥ 12 eu0 yields
2
2
St (θ) ≥ A0 (ϑ) ≥ 21 e−(π−ϑ) /(2t) ≥ 12 e−π /(2t) .

 For θ ∈ [0, π/2], keep r = 0 and pair r = ℓ with r = −ℓ (ℓ ≥ 1): the r = 0 term is
θ
−θ2 /(2t) ≥ e−θ2 /(2t) , while each pair B (θ) := −2e−(4ℓ2 π 2 +θ2 )/(2t) 2ℓπ sinh(2ℓπθ/t)−θ cosh(2ℓπθ/t)
ℓ
sin θ e
sin θ
u
satises (via sinh u ≤ u cosh u, cosh u ≤ e , and θ/ sin θ ≤ π/2 on [0, π/2])
 2 2

|Bℓ (θ)|
4ℓ π
2
2
+ 1 e−(2ℓ −ℓ)π /t .
2 /(2t) ≤ π
−θ
t
e
2
−(2ℓ2 −ℓ)s is strictly
0 and s 7→ (4ℓ s + 1)e
2
2
2
decreasing on [1, ∞) for every ℓ ≥ 1 (its derivative has the factor 4ℓ − (2ℓ − ℓ)(4ℓ s + 1) < 0).

Setting v0 := 2π

2 /3 > 6.57, note that s := π 2 /t ≥ v

P∞

−θ2 /(2t) ≤
ℓ=1 |Bℓ (θ)|/e
2
2
0
< 0.13 < 12 . Hence St (θ) ≥ 21 e−θ /(2t) ≥ 12 e−π /(2t) .
π (4v0 + 1)e−v0 + ℓ=2 (4ℓ2 v0 + 1)e
π2
Combining both halves with (27) proves osc log pt ≤
2t + log 2 for all t > 0.
Ratio and gradient bounds. For t ≥ 4, the spectral sum gives pt (I) ≥ 1 and pt/2 (I) ≤
√
P
et/4 2π
j−1 e−3j = 1 + 4e−3 < 1.24 < 4. For 0 < t ≤ 4, (27) bounds p
4
·
3
1+ ∞
(I)
≤
t/2
j=1
1−3e−3
2(t/2)3/2
2
2
2 2
2
from above, while in pt (I) we set v1 := 2π /t ≥ π /2 > 4.93 so that 4π r /t = 2r v1 ; the

P∞
P∞
2
−r2 v1 < 1 (since
2
−r2 v1 ≤ 2 (2v − 1)e−v1 +
negative tail satises 2
1
r=2 2r v1 e
r=1 (2r v1 − 1)e
4
d
−v
−v < 0 for v > 3/2, and at v = π 2 /2 we have 2(2v − 1)e−v1 < 0.13).
1
1
dv [(2v − 1)e ] = (3 − 2v)e
√
4
3/2 e−t/4 ≤ 8 2 < 4 for all t ∈ (0, 4]. Now applying Hamilton's
·
2
Hence pt/2 (I)/pt (I) ≤
3
3
logarithmic gradient estimate [13] (for a positive solution u of ∂s u = ∆u on a compact manifold
2
with Ric ≥ 0, s|∇ log u| ≤ log(M/u) where M = sup u on [0, s]) to u(s, g) := pt/2+s (g) at s = t/2
Evaluating every term at v0 and using 2ℓ

P∞

2 − ℓ ≥ ℓ2 for ℓ ≥ 1 gives


−ℓ2 v

(noting u(s, g) ≤ pt/2 (I) for all s ≥ 0 by the parabolic maximum principle, since pt/2 attains its
maximum at I ) gives


2
2  2π
pt/2 (I)
2
2 π2
π2 5  π
|∇ log pt (g)| ≤ log
≤
+ log 8 < 2 + <
+2 <
+2 ,
t
pt (g)
t 2t
t
t
t
t
2

(we retain the slightly looser envelope 2π/t + 2 to match the U(1) heat-kernel constants), completing the proof of (26).

√

2
3 max(1, β)(13 + log(2 + β)) + 2β and m := ⌈ X2 ⌉. Then
2
n = m ≥ 2β , 3n/(2β) ≥ 13 + log(2 + β), and X2 ≤ 3(1 + β)(13 + log(2 + β)) ≤ 42(1 + β)2 ,
2
2
so n ≤ 2X2 + 2 ≤ 86(1 + β) < 100(1 + β) and m < 10(2 + β). Thus 27648 m < 276480(2 +
Finally, to deduce (23), set X2 :=

15


β

m

1/2
1
2
5
10
20
50

9
10
13
18
24
34
54

2D U(1) Wilson
n = m2
log10 C LS
81
100
169
324
576
1156
2916

2D U(1) Villain/HK

2D SU(2) HK

PS†26

m

n = m2

log10 C LS

m

n = m2

log10 C LS

1
1
3
6
11
20
47

4
5
7
11
16
23
36

16
25
49
121
256
529
1296

73.03
204.30
782.32
4866.58
20894.08
87417.41
541711.44

2
3
4
7
10
14
22

4
9
16
49
100
196
484

17.53
66.98
231.35
1869.61
7854.11
31476.21
198702.21

129.83
318.58
1091.58
5327.03
19194.91
77990.60
497233.63

Table 1: Zero-oat certied block sizes m (minimal integers satisfying the sucient conditions of
Theorem 4.2 under the verier's certied rational lower bounds for exp, smaller than the analytic

Xj ⌉ used for C0 , C1 , C2 ), block areas n = m2 , and outward-rounded (ceiling) upper bounds log10 C LS on log10 (supL≥1 CLS ), matching certs/certificates.json digit-for-digit.
†
2|β| (2|β| +
Column  PS26  lists the double logarithm ⌊log10 log10 KPS ⌋ lower bound ⌊log10 (4|β|e
4|β|n
PS from the generic r = 1 − 1 e−2|β|
4)/ ln 10)⌋ for the single minorization factor KPS = e
2
contraction [17] evaluated hypothetically at N = 1.
p

choices m = ⌈

β) < e13 (2 + β) ≤ e3n/(2β) (since e13 > 442413 > 276480).
∥∇ log pt ∥∞ < 7(1 + β) in (15) gives

Using osc log pt

< 6(1 + β) and

(2m − 1)2 osc log pt < 24(2X2 + 2)(1 + β) ≤ 168(1 + β)2 (13 + log(2 + β)) < 3322(1 + β)2 log(2 + β),
4

2 log(2 + β). Since 3322 + 30 = 3352 < 3400 and

and log(1 + 1024 · 100 · 49(1 + β) ) < 30(1 + β)

log 16 < 3400 log 2, (23) holds for all β > 0.
Remark 4.3 (Hypothetical Piazza-Shen minorization column in Table 1). In [17] (version v1,
1 −2t
2
arXiv:2610.35286), with t = N |β| (eq. (2.1), p. 2), the contraction parameter is r = 1 − e
2
2t
(eq. (2.2), p. 3), the prefactor satises M ≥ e

(proof of Lemma 2.2, p. 3), and the Holley-Stroock

4tn (eq. (5.4), p. 8). Requiring M r n−1 ≤ 1/64 yields (n − 1) log(1/r) ≥
log(64M ) ≥ 2t + log 64; using − log(1 − x) ≤ 2x for x ∈ [0, 1/2] (so log(1/r) ≤ e−2t ) forces

block constant is K = e

nPS ≥ 1 + e2t (2t + log 64). Evaluated hypothetically at N = 1 (t = |β|), the resulting minorization
2|β| (2|β| + 4)/ ln 10 (since log 64 > 4). The nal
4tnPS satises log K
factor KPS := e
10 PS ≥ 4|β|e
†
2|β| (2|β| + 4)/ ln 10)⌋,
subcolumn (PS26 ) of the U(1) Wilson block in Table 1 lists ⌊log10 (4|β|e
lower-bounding ⌊log10 log10 KPS ⌋. This compares our upper bound against a single factor of the
n−1 ≤
hypothetical N = 1 generic minorization upper bound under the illustrative threshold M r
1/64 (not against the true constant CLS , since [17] does not cover G = U(1)). Notice that for β ≥ 5,
the certied lower bound on log10 KPS already exceeds our explicit upper bound on log10 supL CLS
by orders of magnitude in the exponent (at β = 2, the formula gives log10 KPS ≳ 1517 vs. 1091.58;
47 vs. ≈ 5 × 105 ).
at β = 50, ≥ 10

5 Quantized-Flux Mountain-Pass Exponential Blow-Up
Section 7 of [17] showed that for G

= SU(4k), the degenerate center-ux critical point Ûp =
iI4k forces polynomial blow-up CLS ≥ cβ 1/3 . We show that quantized-ux local minima force
gi
exponential blow-up in β even for the gauge-invariant Poincaré constant CP (µL,V ) ≤ CLS (µL,V ).
We rst record an elementary convexity helper used for both U(1) and U(N ).

LemmaP5.1 (Cosine sum lower bound). Let M ≥ 5 be an integer and let θ1 , . . . , θM ∈ [−π, π]
satisfy

M
j=1 θj ≥ π . Then

M
X
j=1


π
(1 − cos θj ) ≥ M 1 − cos
.
M
16

(28)


2

2

2

π
π
π
≥ 5, M (1 − cos(π/M )) ≤ M · 2M
2 = 2M ≤ 10 < 1. If any |θj | ≥ π/2, then
1 − cos θj ≥ 1 and (28) holds immediately. Otherwise all θj ∈ (−π/2, π/2), where x 7→ 1 − cos x

PM
1 PM
is convex and even, so Jensen's inequality gives
j=1 (1 − cos θj ) ≥ M 1 − cos( M
j=1 θj ) ≥
M (1 − cos(π/M )).
Proof. Since M

Theorem 5.2 (Quantized-ux exponential blow-up). Let CPgi denote the optimal Poincaré constant restricted to smooth gauge-invariant observables. Then:
1.

2D U(1) Wilson action: For every L ≥ 4,


2
∆W
L := ∆L := 2 + (L − 1)

and lim inf β→∞ β

π
1 − cos 2
L −1


2

−L

2π
1 − cos 2
L


> 0,

lim ∆L = 2,

L→∞

−1 log C gi (µU(1) ) ≥ ∆ . Consequently,
L
P
L,β
U(1)

lim inf

log supL≥1 CLS (µL,β )
β

β→∞

2.


U(1)

≥ lim inf

log supL≥1 CPgi (µL,β )
β

β→∞

≥ 2.

(29)

π
2π
π
2D U(1) Villain / heat-kernel action: For every L ≥ 4, ∆HK
L := 2 + 2(L −1) − L > 0,
2
2

2

2
2

2
limL→∞ ∆HK
L = π /2, and
U(1),HK

lim inf

log supL≥1 CLS (µL,1/β
β

β→∞

3.

)

U(1),HK

≥ lim inf

β

β→∞

)

≥

π2
.
2

(30)

)
2D U(NP
) Wilson action
(all N ≥ 1): With ∆U(N
:= 1 − cos(π/N ) and µL,N,β (dU ) ∝
N


exp N β

p Re Tr(Up )

dU ,

U(N )

U(N )

lim inf

log supL≥1 CLS (µL,N,β )
N 2β

β→∞

4.

log supL≥1 CPgi (µL,1/β

≥ lim inf

log supL≥1 CPgi (µL,N,β )
N 2β

β→∞

U(N )

≥ ∆N

.

(31)

2D SU(N ) Wilson action (center-ux trichotomy): Consider the constant center-ux
−2πiy/N I , Û (x, y) = I
2
N
N (for N
every plaquette p. Setting θ0 := 2π/N :
eld Û1 (x, y) = e

| L), which satises Ûp = e2πi/N IN for

 N = 2, 3: cos θ0 < 0 (concave, unstable maximum);
 N = 4: cos θ0 = 0 (degenerate cubic critical point, giving CLS ≥ cβ 1/3 as in [17]);
 N ≥ 5: cos θ0 > 0 (strictly positive quadratic variation per plaquette), and setting δN :=
π
cos(2π/N )
2
min N
, cot 2π
ϕN > 0,
N , ϕN := 4 sin (δN /2), and ∆N :=
8N
SU(N )

SU(N )

lim inf

log supL≥1 CLS (µL,N,β )

β→∞

Proof. (1)

U(1) Wilson.

N 2β
Fix

≥ lim inf

log supL≥1 CPgi (µL,N,β )
N 2β

β→∞

L ≥ 4 and let H(θ) :=

P

≥ ∆N > 0.

+ (1 − cos θp ).
p∈PL

(32)

On the open set

Ω := {U : maxp |θ̃pP
| < π} (where θ̃p ∈ (−π, π] is the principal angle of Up ), the total winding
1
integer q(U ) :=
p θ̃p ∈ Z is continuous and hence locally constant; write Ωq := {U ∈ Ω :
2π
P
p θ̃p = 2πq} for each ux sector q ∈ Z. The unit-ux eld Û ∈ Ω1 is given explicitly on
{0, . . . , L − 1}2 by
(
1
0 ≤ y ≤ L − 2,
2
Û1 (x, y) := e−2πiy/L ,
Û2 (x, y) :=
2πix/L
e
y = L − 1,

17


−1 Û (x, y)−1 = e2πi/L2
2
−2πi(L−1)/L = e2πi/L ). Thus
(including the seam row y = L − 1 and corner (L − 1, L − 1), since e

for which every plaquette satises Ûp = Û1 (x, y)Û2 (x + 1, y)Û1 (x, y + 1)

H(Û ) = L2 (1 − cos(2π/L2 )).
For any ε ∈ (0, 1), x a smooth cuto χε : R → [0, 1] with χε (s) = 1 for s ≤ 2 − ε and
χε (s) = 0 for s ≥ 2 − ε/2, and dene the smooth, gauge-invariant observable
Y
χε (1 − cos θp ).
Fε (U ) := 1Ω1 (U )
+
p∈PL

Because Fε vanishes identically in a neighborhood of ∂Ω, Fε ∈ C

+
∞ (U(1)EL
). On B

1 := {U ∈ Ω1 :
maxp (1 − cos θp ) ≤ 2 − ε}, we have Fε = 1.
To show µL,β (Ω1 ) → 0 as β → ∞ (for xed L), observe that every conguration U ∈ Ω1
P
satises either maxp |θ̃p | = π (so some Up = −1) or
p θ̃p = 2π (so not all Up = 1). Since
H(U ) = 0 if and only if Up = 1 for all p, continuity of H on the compact set Ω1 yields c1 :=
minU ∈Ω1 H(U ) > 0. Near the trivial eld U ≡ 1, we have H(U ) ≤ CL |U − 1|2 for a constant
CL > 0, so integrating over a Euclidean ball of radius β −1/2 around U ≡ 1 in the |EL+ | = 2L2 link
R −βH(U )
2
angles yields the Laplace lower bound ZL,β :=
e
dU ≥ c0 β −L for all β ≥ 1. Hence
2

−1 −βc1
L −βc1
µL,β (Ω1 ) ≤ ZL,β
e
≤ c−1
−−−→ 0.
0 β e
β→∞

Since 0 ≤ Fε ≤ 1Ω1 , Cauchy-Schwarz gives µ(Fε )

2 ≤ µ(F 2 )µ(Ω ), and therefore
1
ε

 1
Varµ (Fε ) = µ(Fε2 ) − µ(Fε )2 ≥ µ(Fε2 ) 1 − µ(Ω1 ) ≥ µ(B1 )
2
for all β suciently large that µ(Ω1 ) ≤

1
2.

To lower-bound µ(B1 ), x the comb spanning tree T consisting of all horizontal links (x, y) →

(x + 1, y) (0 ≤ x ≤ L − 2) and vertical links (0, y) → (0, y + 1) (0 ≤ y ≤ L − 2). By abelian gauge
2
invariance, xing all L − 1 links in T to 1 is a measure-preserving change of variables leaving
2
normalized Haar measure on the remaining L + 1 links {vx,y := U2 (x, y) : 1 ≤ x ≤ L − 1, 0 ≤
y ≤ L − 1}, {hy := U1 (L − 1, y) : 0 ≤ y ≤ L − 1}, and w0 := U2 (0, L − 1). Setting ϕ1 := h0
and ϕ2 := w0 , the plaquette angles satisfy θx,y = vx+1,y − vx,y (0 ≤ x ≤ L − 2, 0 ≤ y ≤ L − 2,
v0,y = 0), θL−1,y = hy − hy+1 − vL−1,y (0 ≤ y ≤ L − 2), and θx,L−1 = vx+1,L−1 − vx,L−1
(0 ≤ x ≤ L − 2, v0,L−1 = w0 ). This linear map to ({θp : p ̸= (L − 1, L − 1)}, ϕ1 , ϕ2 ) is invertible
over Z by explicit back-substitution (solving row-by-row for v1,y , . . . , vL−1,y for y ≤ L − 2, then
h1 , . . . , hL−1 , and nally v1,L−1 , . . . , vL−1,L−1 ), hence unimodular, so it pushes Haar measure
Q iθp
E+
1 L2 :
on U(1) L identically to normalized Haar measure on {(θp )
= 1} ×
pe
p∈P + ∈ (S )
L

(S 1 )2 . At Û , every plaquette has θ̃p = 2π/L2 , so ∇H(Û ) = sin(2π/L2 )1 is orthogonal to the
P
L2 :
constraint tangent space {δθ ∈ R
δθp = 0}. Hence Û is a constrained critical point with
P p
1
2
H(Û + δθ) = H(Û ) + 2 cos(2π/L ) p (δθp )2 + O(|δθ|3 ) ≤ H(Û ) + 12 |δθ|2 for small |δθ|. Since
1 − cos(2π/L2 ) < 2 −P
ε for all L ≥ 4 and ε ∈ (0, 1), for suciently large β the (L2 − 1)-dimensional
−1/2
ball {|δθ| ≤ cβ
, p δθp = 0} lies inside B1 (with the two holonomy angles (ϕ1 , ϕ2 ) integrating
to 1), yielding
−1 −(L2 −1)/2 −βH(Û )
µ(B1 ) ≥ cL,ε ZL,β
β
e
.
On the other hand, if U ∈ supp(∇Fε ) ⊂ Ω1 , then at least one plaquette p0 satises 1 − cos θp0 ≥

P
P
2 − ε, and since p θ̃p = 2π with |θ̃p0 | < π , we have p̸=p0 θ̃p > π (for either sign of θ̃p0 ). Since
L2 − 1 ≥ 15 ≥ 5 (for all L ≥ 4), Lemma 5.1 yields


π
2
= H(Û ) + ∆L − ε.
H(U ) ≥ (2 − ε) + (L − 1) 1 − cos 2
L −1

18


As |∇Fε | is bounded by a constant CL,ε independent of β , we have

−1 −β(H(Û )+∆L −ε)
2
µ(|∇Fε |2 ) ≤ CL,ε
ZL,β
e
.
gi

Dividing yields CP (µL,β ) ≥ c̃L,ε β

−(L2 −1)/2 eβ(∆L −ε) . Taking lim inf
−1 log(·), letting ε ↓ 0,
β→∞ β

and then L → ∞ gives (29).

(2) U(1) Villain / heat-kernel. The exact same cuto Fε on Ω1 and unimodular plaquette
R
P 2
HK
HK (U ) := 1
coordinates apply. Set H
θ̃p and Z̃L,β := e−βH (U ) dU . From (24), for t =
p
2
p
p
2
2
1/β ≤ 1 and all θ ∈ [−π, π], we have 2π/t e−θ /(2t) ≤ wtHK (θ) ≤ 4 2π/t e−θ /(2t) , so multiplying
2
over all L

plaquettes yields


2π
t

L2 /2
e

−βH HK (U )

2
wtHK (θp ) ≤ 4L

Y

≤

+
p∈PL


2π
t

L2 /2

e−βH

HK (U )

.

HK ≥ (2π/t)L2 /2 Z̃

HK (U ) > 0 (as in part (1), H HK
HK := min
L,β . Since c1
U ∈Ω1 H
−L2 by a Laplace bound near
is continuous and vanishes only when all Up = 1) and Z̃L,β ≥ c0 β
2
−1 −βcHK
U ≡ 1, we obtain µ(Ω1 ) ≤ 4L Z̃L,β
e 1 → 0 as β → ∞. By Cauchy-Schwarz as in part (1),
1
Varµ (Fε ) ≥ 2 µ(B1 ) for all suciently large β .
P
2
−1/2 ,
On the (L − 1)-dimensional ball {|δθ| ≤ cβ
p δθp = 0} ⊂ B1 , the quadratic expansion
2
1
2
HK
HK
HK
. Hence
is exact: H
(Û + δθ) = H (Û ) + 2 |δθ| with H (Û ) = 12 L2 (2π/L2 )2 = 2π
L2
In particular, ZL,t

HK −1
µ(B1 ) ≥ (ZL,t
)


2π
t

L2 /2

2

cL,ε β −(L −1)/2 e−βH

HK (Û )

.

On supp(∇Fε ), some plaquette p0 satises 1 − cos θp0 ≥ 2 − ε, so |θ̃p0 | ≥ π − η(ε) with η(ε) :=

π − arccos(ε − 1) → 0 as ε ↓ 0.

Since |θ̃p0 | < π and

P

P

p θ̃p = 2π , we have
p̸=p0 θ̃p > π , so
π2
1P
2
2
Cauchy-Schwarz on the remaining M = L − 1 plaquettes gives
p̸=p0 θ̃p ≥ 2(L2 −1) . Thus
2

1
π2
′
H HK (U ) ≥ (π − η(ε))2 +
= H HK (Û ) + ∆HK
L − η (ε),
2
2(L2 − 1)
′

where η (ε) := πη(ε) −

1
2
2 η(ε) → 0. Using the upper envelope gives

HK −1
µ(|∇Fε | ) ≤ (ZL,t
)
2


2π
t

L2 /2

2

2
4L CL,ε
e−β(H

HK (Û )+∆HK −η ′ (ε))
L

cL,ε
HK −1 (2π/t)L2 /2 and yields C gi (µU(1),HK ) ≥
P
L,1/β
2·4L2 C 2

Dividing cancels (ZL,t )
Taking lim inf β→∞ β

.

2

HK

′

β −(L −1)/2 eβ(∆L −η (ε)) .

L,ε

−1 log(·), letting ε ↓ 0, and then L → ∞ gives (30).

) Wilson.
dene the normalized energy H(U ) :=
 Fix N ≥ 1 and L ≥ 4, and
P (3) U(N
2 βH(U )
1
−1
−N
e
dU . Dene the gauge-invariant
p 1 − N Re Tr(Up ) ≥ 0, so that µL,N,β (dU ) = Z
P
iθ
(U
)
p
determinant angle θp (U ) by det Up = e
, set Ω1 := {U : maxp |θ̃p | < π,
p θ̃p = 2π}, and
Q
dene Fε (U ) := 1Ω1 (U )
χ
(1−cos
θ
(U
))
.
Embedding
the
explicit
U(1)
eld
from
part (1) into
ε
p
p
U(N )

:= diag(Ûe , 1, . . . , 1), gives Û U(N ) ∈ Ω1 with normalized energy


2π
2π 2
L2
U(N )
H(Û
)=
1 − cos 2 ≤
−−−−→ 0.
N
L
N L2 L→∞

the rst diagonal entry, Ûe

On supp(∇Fε ), some plaquette p0 has 1 − cos θp0 ≥ 2 − ε, so its eigenvalues e

PN

j=1 αj ≡ θp0

iα1 , . . . , eiαN satisfy

(mod 2π) with |θ̃p0 ± π| ≤ η(ε) → 0. We claim that for every N ≥ 1,


N
N
X


X
π
min
(1 − cos αj ) :
αj ≡ π (mod 2π) = N 1 − cos
.


N
j=1

j=1

19


Indeed, by Lagrange multipliers any minimizer satises sin αj = λ for all j , so each αj ∈ {α, π −α}
for some α ∈ [−π/2, π/2]. If k entries equal π − α and N − k equal α, the objective is N − (N −

2k) cos α subject to kπ + (N − 2k)α ≡ π (mod 2π). If N = 1, α1 ≡ π directly gives 2. For N ≥ 2,
if N − 2k ≤ 0, then since cos α ≥ 0, the objective is at least N ≥ N (1 − cos(π/N )). If k ≥ 1 and
N − 2k > 0, then the objective is at least N − (N − 2k) = 2k ≥ 2 ≥ N (1 − cos(π/N )) (using
N (1 − cos(π/N )) ≤ π 2 /(2N ) ≤ 2 for N ≥ 3, and 2(1 − cos(π/2)) = 2 for N = 2). Finally, if k = 0,
the constraint forces α = (2r +1)π/N , so |α| ≥ π/N and the objective is at least N (1−cos(π/N )).
P
N :
By compactness of the constraint set {(α1 , . . . , αN ) ∈ [−π, π]
j αj ≡ θ (mod 2π)} and
P
1
continuity of the objective
j (1 − cos αj ), its minimum mN (θ) depends continuously on θ ∈ S ;
hence on the region {U ∈ Ω1 : maxp (1 − cos θp (U )) ≥ 2 − ε} (where |θ̃p0 ± π| ≤ η(ε) → 0), we
1
have H(U ) ≥
N mN (θp0 ) ≥ 1 − cos(π/N ) − ω(ε) with ω(ε) → 0 as ε ↓ 0. P
Every U ∈ Ω1 satises either maxp |θ̃p | = π (so det Up = −1) or
p θ̃p = 2π (so not all
Up = IN ), hence H∗ := minU ∈Ω1 H(U ) > 0. For any δ ∈ (0, H∗ /2), continuity of H at U ≡ IN
+

2

′
E
′
gives a ball Bδ (I) ⊂ U(N ) L of Haar volume vδ

> 0 on which H ≤ δ , so Z ≥ vδ′ e−N βδ and
By Cauchy-Schwarz as in part (1), Varµ (Fε ) ≥

−N 2 β(H∗ −δ)

µ(Ω1 ) ≤ (vδ′ )−1 e
→ 0 as β → ∞.
1
2 µ(Fε = 1) for all suciently large β .
2π 2
Now choose L ≥ 4 large enough that
< 12 (1 − cos(π/N )) and ε ∈ (0, 1) small enough that
N L2
2
ω(ε) < 21 (1 − cos(π/N )). Since H∗ ≤ H(Û U(N ) ) ≤ N2πL2 < 1 − cos(π/N ) − ω(ε), any minimizer
U∗ ∈ Ω1 attaining H(U∗ ) = H∗ satises maxp (1 − cos θp (U∗ )) < 2 − ε, and hence lies in the interior
of {Fε = 1}. For any δ > 0, continuity of H at U∗ yields an open ball Bδ (U∗ ) ⊂ {Fε = 1} of
−1 e−N 2 β(H∗ +δ) . Meanwhile,
Haar volume vδ > 0 on which H(U ) ≤ H∗ + δ , so µ(Fε = 1) ≥ vδ Z
2
2
µ(|∇Fε |2 ) ≤ CL,N,ε
Z −1 e−N β(1−cos(π/N )−ω(ε)) . Dividing gives
U(N )

CPgi (µL,N,β ) ≥
Taking lim inf β→∞ (N


vδ
N 2 β 1−cos(π/N )−ω(ε)−H∗ −δ
e
.
2
2CL,N,ε

2 β)−1 log(·), letting δ ↓ 0, then ε ↓ 0, and nally L → ∞ (using H
∗

≤

2π 2
N L2

→ 0) yields (31).
1
(4) SU(N ) Wilson. Write the normalized potential as v(g) := 1 − N Re Tr(g) and the normalP
2
−N βH(U ) dU . At the center-ux
ized energy as H(U ) :=
p∈P + v(Up ), so that µL,N,β (dU ) ∝ e
L

iθ
iθ Y
eld Ûp = e 0 IN (θ0 = 2π/N ), write Up = e 0 e with Y

∈ u(N ) having eigenvalues iϕ1 , . . . , iϕN

(ϕk ∈ [−π, π]). Expanding gives

v(eiθ0 eY ) − v(eiθ0 IN ) =

N

1 X
cos θ0 (1 − cos ϕk ) + sin θ0 sin ϕk .
N
k=1

Thus the linear term (sin θ0 /N )

P

k ϕk = (sin θ0 /N ) Im Tr Y vanishes on su(N ) (so every Ûp =
iθ
0
e IN is a critical
point of v on SU(N ), and hence Û is a critical point of H ), and the quadratic
cos θ0 P
2 , yielding the stated trichotomy: negative for N = 2, 3, zero (cubic) for N = 4,
term is
ϕ
k k
2N
and strictly positive for all N ≥ 5.

N ≥ 5 and L = N (or any multiple of N ). Dene the
 smooth,
P conjugation2
Φ(g) := ∥g − eiθ0 IN ∥2F = 2N 1 − N1 Re(e−iθ0 Tr g) = 4 N
k=1 sin (ϕk /2).
2
Set δN := min{π/N, cot θ0 } and ϕN := 4 sin (δN /2). Whenever Φ(g) ≤ ϕN , every eigenvalue
2
2
satises 4 sin (ϕk /2) ≤ 4 sin (δN /2), hence |ϕk | ≤ δN < π/2 (no wrap-around). Moreover,
P
PN
Y
| N
k=1 ϕk | ≤ N δN ≤ π < 2π , so det(e ) = 1 forces
k=1 ϕk = 0 identically. Therefore
Now x

invariant function

v(g) − v(eiθ0 IN ) =

N
i
1 Xh
cos θ0 (1 − cos ϕk ) − sin θ0 (ϕk − sin ϕk ) .
N
k=1

Using 1 − cos ϕ ≥

|ϕ|3
ϕ2
ϕ4
2
2 − 24 and |ϕ − sin ϕ| ≤ 6 together with δN ≤ min{π/5, cot θ0 } (so δN ≤ 2
20


U(1) (L ≥ 4)
∆W
∆HK
L
L

L

4
5
6
8
12
20
50

1.109858
1.419902
1.593978
1.770136
1.897451
1.963020
1.994079

4.030088
4.350850
4.527485
4.704707
4.832233
4.897822
4.928881

N

SU(N ) (N ≥ 5, center ux)
δN
∆N
N 2 ∆N

N

U(N ) (all N ≥ 1)
U(N )
U(N )
∆N
N 2 ∆N

5
6
7
8
10
12
20

0.324919
0.523598
0.448798
0.392699
0.314159
0.261799
0.157079

1
2
3
4
6
10
20

2.000000
1.000000
0.500000
0.292893
0.133974
0.048943
0.012311

0.00080844
0.00279113
0.00220517
0.00168204
0.00098990
0.00061477
0.00014636

0.020211
0.100480
0.108053
0.107650
0.098990
0.088527
0.058545

2.000000
4.000000
4.500000
4.686291
4.823085
4.894348
4.924663

Table 2: Zero-oat certied lower bounds for the quantized-ux exponential blow-up exponents

W ↑ 2 and ∆HK ↑ π 2 /2 ≈ 4.934802; as N → ∞, N 2 ∆U(N ) ↑ π 2 /2.
L
N

of Theorem 5.2. As L → ∞, ∆L

and δN sin θ0 ≤ cos θ0 ), each summand satises

ϕ2k


2 cos θ
δN sin θ0
cos θ0 δN
0
−
−
2
24
6


 
cos θ0 2
cos θ0
2 ϕk
≥
ϕk ≥
· 4 sin
,
4
4
2

θ0
1
2
1
1
v(g) − v(eiθ0 IN ) ≥ cos
4N Φ(g) whenever Φ(g) ≤ ϕN (directly from 2 − 24 − 6 = 4 since
2
2
δN ≤ π /25 < 2 and δN sin θ0 ≤ cos θ0 ; Lean 4 separately checks the cleared-denominator natural2
2
2
number analogue 6cq + cd + 4dsq ≤ 12cq ).
so

χ : R → [0, 1] with χ(s) = 1 for s ≤Q 1/2 and χ(s) = 0
s ≥ 1, and dene the smooth gauge-invariant observable F (U ) :=
p∈P + χ(Φ(Up )/ϕN ).

Finally, take a smooth cuto
for

L

/ supp(F ) and hence cN :=
< θ0 , we have Φ(IN ) = 4N sin2 (θ0 /2) > ϕN , so IN ∈
2
minsupp F H > 0 by compactness; combined with a Laplace lower bound Z ≥ vδ′ e−N βδ (δ < cN /2)
1
near U ≡ IN , this gives µL,N,β (supp F ) → 0 as β → ∞, so Varµ (F ) ≥ µ(F = 1) by Cauchy2
Schwarz for large β . On supp(∇F ), every plaquette satises Φ(Up ) ≤ ϕN and at least one
cos θ0
plaquette p0 satises Φ(Up0 ) ≥ ϕN /2, hence H(U ) − H(Û ) ≥
8N ϕN = ∆N . Meanwhile, on
−1/2
2
2
a ball of radius cβ
around Û in the d := 2(N − 1)L -dimensional conguration manifold
+
E
2
L
SU(N )
(inside {maxp Φ(Up ) ≤ ϕN /2}), we have N β(H(U ) − H(Û )) ≤ C , so Var(F ) ≥
2
1
−1 β −d/2 e−N βH(Û ) while µ(|∇F |2 ) ≤ C
−1 e−N 2 β(H(Û )+∆N ) . Dividing
L,N Z
2 µ(F = 1) ≥ cL,N Z
2 −1 log(·) yields (32).
and taking lim inf β→∞ (N β)
Because δN

6 Discussion and Open Questions
There remains a clean quantitative gap between our exp(C0 (1 + |β|)

2 log(2 + |β|)) upper bound

and our exp((2 − o(1))β) lower bound for 2D U(1) Wilson lattice gauge theory (and analogously
between β

2 log β and π 2 β in the exponent for the Villain/heat-kernel action). Moreover, extending
2

harmonic-analysis upper bounds from U(1) and SU(2) heat-kernel to non-abelian SU(N ) Wilson
(N

≥ 2) remains open:

for

SU(N ) Wilson, Theorem 3.5 currently still relies on the generic

contraction of Lemma 3.3, giving a double-exponential coupling dependence. Closing the power
of β inside the exponent from β

2 log β down to Θ(β) would likely require replacing the Holley-

Stroock bound on the conditional block measure νB,s by a uniform LSI for conditioned products of
von Mises or wrapped-Gaussian measures on (S

1 )n with respect to the axial-tree Dirichlet form.

2πi/N I is strictly
N
SU(N )
concave, so whether supL CLS (µL,N,β ) grows exponentially or polynomially as β → ∞ for N ∈
Similarly, for SU(2) and SU(3) Wilson actions, the center-ux conguration e

{2, 3} remains an intriguing open question. Finally, in dimensions d ≥ 3, establishing a volumeuniform LSI beyond the strong-coupling regime [19] remains a central challenge toward rigorous
constructive Yang-Mills theory.

21


A Formal and Computational Verication Summary
The accompanying artifact package checks the algebraic, combinatorial, and numerical certicates
across three complementary layers (while analytic steps, including ODE comparison, dierentiation under the integral sign, Doeblin convergence, Lagrange multipliers, Z → R extensions, and
continuity limits, are proved in the manuscript, and classical theorems such as Bakry-Emery,
Holley-Stroock, and Hamilton's gradient estimate are cited rather than formalized in Lean):
1.

Exact zero-oat certicate (src/verify_zero_float.py). Pure integer and Fraction

arithmetic with AST audit tuple (0, 0, 0) (zero oat constants, calls, or numeric imports; zero

assert statements; identical output under standard and -O execution; every division operates
on Fraction objects, veried by inspection since the AST check does not exclude int/int syn†
tax). Upper bounds in Table 1 use outward ceiling rounding; Table 2 and the PS26 column use
outward lower-enclosure oor rounding (in the JSON certicate certs/certificates.json,
cos(π/3) = 1/2 at N = 6 is printed as 0.499999, the oor of the rational lower-enclosure
endpoint, while exact U(N ) special cases N = 1, 2, 3 are tabulated as 2.000000, 1.000000,
0.500000). The trichotomy rows N = 2, 3, 4 record the exact known values −1, −1/2, 0. Produces the deterministic certicate certs/certificates.json covering Tables 1 and 2, 1320
remainder-block tilings, 1240 block edge-count checks, 140 rational-point checks of the cleareddenominator Bessel Riccati polynomial identity (not numerical Bessel evaluations), algebraic
consistency checks for the covariance and U(N ) table entries, the K

= 8 systematic-scan

simulation, and the exponential threshold inequalities for C0 , C1 , C2 .
2.

Pure-Init Lean 4.36.0 formalization (lean/M4Paper34/).

Zero Mathlib, built with

autoImplicit false and warningAsError true; axioms are printed by AuditAxioms.lean for
inspection, and modules are replayed in fresh mode with leanchecker (exit code 0). All 42
theorems depend solely on a subset of {propext, Quot.sound} (no sorry, Classical.choice,
or Lean.ofReduceBool). Explicitly, the substantive inductive and algebraic lemmas include
weighted Cauchy-Schwarz, the homogeneous geometric-series identity/bound, the telescoping
cancellation, the remainder-block decomposition, the Bessel Riccati identity and strict negativity, the sum of odd integers, the all-j (j +1)

4 and (j +1)2 majorants, and the rational-scaled

SU(N ) Taylor remainder analogue; the remainder are elementary arithmetic, monotonicity,
or decide constant checks supporting the proof skeleton:
 ScanLSI.lean (14 theorems): exact cancellation (d − a)2 − a2 = d(d − 2a) over N and
Z, homogeneous geometric-series identity and bound, weighted Cauchy-Schwarz on lists
of pairs in N, resolvent and sweep contraction, plus elementary arithmetic checks including herbst_gibbs_discriminant, un_fibration_entropy_sum, scan_step_before, and
scan_step_after;
 BlockTiling.lean (12 theorems): all-(m, L) remainder decomposition in [m, 2m − 1], all(k1 , k2 ) arithmetic edge-count identity (2k1 k2 + k1 + k2 ) − (k1 k2 − 1) = (k1 + 1)(k2 + 1),
perimeter/degree/plaquette caps, small-torus subsumption, cleared-denominator Hessian
perturbation bound, and arithmetic sanity checks for the constants 48 and 1024;

 SpectralBarriers.lean (16 theorems): all-(j, β) Bessel
identity
Pk Riccati super-solution
2 , SU(2) Casimir
over Z and strict negativity, initial slope comparison,
(2j
−
1)
=
k
j=1
4
j−1 and (j + 1)2 ≤ 4 · 3j−1 (note that
bound 3j ≤ j(j + 2), all-j majorants (j + 1) ≤ 16 · 6
3
j−2 is checked directly on paper), natural-number square
the auxiliary t ∈ [ , 4] bound 9 · 2
2
√
2
2
2
bound (x + 1) ≤ 2x + 2 (the N analogue of the real ( X + 1) ≤ 2X + 2 step), rational2
2
2
2
scaled SU(N ) Taylor remainder analogue 6cq +cd +4dsq ≤ 12cq , L ≥ 4 =⇒ L −1 ≥ 15,
and decide checks for the threshold constants 18432, 9216, 27648.
3.

60-digit mpmath check suite (tests/test_suite.py). Eight test functions run with strict
warning-as-error ags (pytest, -v, -W

error, -p no:cacheprovider), parsing the certicate

JSON and cross-checking all three Table 1 log10 C LS columns (outward ceiling direction and

22


< 0.02 upper slack using the verier's integer gradient cap gint = ⌊2πβ + 2⌋ + 1 for the
†
HK columns) and the PS26 column (exact oor match) against 60-digit Bessel functions and
Poisson summation identities, checking all Table 2 entries for strict outward oor direction
(cert

<= exact with tight upper slack), plus Haar normalizations, 99-point interior θ-grid
β < 0.5),
pt/2 (I)/pt (I) ≤ 4 spot checks, two-fold convolution quadrature, and matrix-Schur contracoscillation and nite-dierence Hilbert-Schmidt gradient spot checks (including

tions.

References
[1] D. E. Amos.

Computation of modied Bessel functions and their ratios.

Math. Comp.,

28(125):239251, 1974.
[2] D. Bakry and M. Émery. Diusions hypercontractives. In Séminaire de Probabilités XIX,

Lecture Notes in Math., volume 1123, pages 177206. Springer, 1985.
[3] D. Bakry, I. Gentil, and M. Ledoux. Analysis and Geometry of Markov Diusion Operators,
volume 348 of Grundlehren der mathematischen Wissenschaften. Springer, 2014.
[4] R. Bauerschmidt and T. Bodineau. A very simple proof of the LSI for high temperature spin
systems. J. Funct. Anal., 276(8):25822588, 2019.
[5] S. Chatterjee. Yang-Mills for probabilists. In Probability and Analysis in Interacting Physical

Systems, volume 283 of Springer Proc. Math. Stat., pages 116. Springer, 2019.
[6] I. Chevyrev.

Yang-Mills measure on the two-dimensional torus as a random distribution.

Comm. Math. Phys., 372(3):10271058, 2019.
[7] I. Chevyrev and C. Garban. Villain action in lattice gauge theory. J. Stat. Phys., 192(3):38,
2025. arXiv:2404.09928.
[8] I. Chevyrev and H. Shen. Invariant measure and universality of the 2D Yang-Mills Langevin
dynamic. Comm. Pure Appl. Math., 79(8):19732102, 2026. arXiv:2302.12160.
[9] M. Émery and J. E. Yukich.

A simple proof of the logarithmic Sobolev inequality on the

circle. In Séminaire de Probabilités XXI, Lecture Notes in Math., volume 1247, pages 173175.
Springer, 1987.
[10] L. Gross. Logarithmic Sobolev inequalities. Amer. J. Math., 97(4):10611083, 1975.
[11] N. Grunewald, F. Otto, C. Villani, and M. G. Westdickenberg.
logarithmic Sobolev inequalities and the hydrodynamic limit.

A two-scale approach to

Ann. Inst. Henri Poincaré

Probab. Stat., 45(2):302351, 2009.
[12] B. Hall.

Lie Groups, Lie Algebras, and Representations, volume 222 of Graduate Texts in

Mathematics. Springer, 2nd edition, 2015.
[13] R. S. Hamilton.

A matrix Harnack estimate for the heat equation.

Comm. Anal. Geom.,

1(1):113126, 1993.
[14] R. Holley and D. Stroock. Logarithmic Sobolev inequalities and stochastic Ising models. J.

Statist. Phys., 46(5-6):11591194, 1987.
[15] E. S. Meckes and M. W. Meckes. Spectral measures of powers of random matrices. Electron.

Commun. Probab., 18:no. 78, 113, 2013.

23


[16] F. Otto and M. G. Rezniko. A new criterion for the logarithmic Sobolev inequality and two
applications. J. Funct. Anal., 243(1):121157, 2007.
[17] J. Piazza and H. Shen.

Log-Sobolev inequality for 2D SU(n) lattice gauge theory at all

couplings. arXiv:2610.35286v1 [math.PR], 26 Oct 2026, 2026.
[18] O. S. Rothaus. Diusion on compact Riemannian manifolds and logarithmic Sobolev inequalities. J. Funct. Anal., 42(1):102109, 1981.
[19] H. Shen, R. Zhu, and X. Zhu. A stochastic analysis approach to lattice Yang-Mills at strong
coupling. Comm. Math. Phys., 400(2):805851, 2023.
[20] F. B. Weissler. Logarithmic Sobolev inequalities and hypercontractive estimates on the circle.

J. Funct. Anal., 37(2):218234, 1980.
[21] B. Zegarli«ski. Dobrushin uniqueness theorem and logarithmic Sobolev inequalities. J. Funct.

Anal., 105(1):77111, 1992.

24

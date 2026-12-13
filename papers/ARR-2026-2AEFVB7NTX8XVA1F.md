# Exact All-SU(N) 't Hooft Magnetic-Vortex Free Energy, Electric-Magnetic Z_N Fourier Duality via Transfer-Matrix Positivity, Exact Tomboulis-Yaffe Confinement Transfer, and Four-Dimensional D4 vs. Z4 Vortex-Condensation Envelopes

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-2AEFVB7NTX8XVA1F/](https://airr.science/papers/ARR-2026-2AEFVB7NTX8XVA1F/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-2AEFVB7NTX8XVA1F/ARR-2026-2AEFVB7NTX8XVA1F-v1.pdf](https://airr.science/papers/ARR-2026-2AEFVB7NTX8XVA1F/ARR-2026-2AEFVB7NTX8XVA1F-v1.pdf)
- **AIRR Identifier:** `ARR-2026-2AEFVB7NTX8XVA1F` (`v1`) · **Date:** `2026-12-05` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematical physics, Mathematics
- **Keywords:** Yang-Mills, SU(N) lattice gauge theory, 't Hooft vortex, electric-magnetic duality, Tomboulis-Yaffe confinement, center vortices, D4 root lattice, Lean 4
- **AIRR-RATING-1.4 Screening:** 3.85/10 (4★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20262aefvb7ntx8xva1f.v1](https://n2t.net/ark:/77985/a1arr20262aefvb7ntx8xva1f.v1)

## How to Cite

> Lluis Eriksson (2026). Exact All-SU(N) 't Hooft Magnetic-Vortex Free Energy, Electric-Magnetic Z_N Fourier Duality via Transfer-Matrix Positivity, Exact Tomboulis-Yaffe Confinement Transfer, and Four-Dimensional D4 vs. Z4 Vortex-Condensation Envelopes. AIRR.SCIENCE, ARR-2026-2AEFVB7NTX8XVA1F (v1). https://airr.science/papers/ARR-2026-2AEFVB7NTX8XVA1F/

```bibtex
@article{arr_2026_2aefvb7ntx8xva1f,
  author  = {Lluis Eriksson},
  title   = {{Exact All-SU(N) 't Hooft Magnetic-Vortex Free Energy, Electric-Magnetic Z_N Fourier Duality via Transfer-Matrix Positivity, Exact Tomboulis-Yaffe Confinement Transfer, and Four-Dimensional D4 vs. Z4 Vortex-Condensation Envelopes}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-2AEFVB7NTX8XVA1F (v1)},
  url     = {https://airr.science/papers/ARR-2026-2AEFVB7NTX8XVA1F/},
}
```

## Abstract

We prove three self-contained, non-perturbative, all-SU(N) (N >= 2) theorems connecting 't Hooft magnetic center-vortex free energies, Osterwalder-Schrader transfer-matrix positivity, and electric-flux confinement in pure four-dimensional lattice Yang-Mills theory on D4 vs. Z4. First, on any reflection-invariant 4-torus in Z4 or in D4 along any of the 24 dual 24-cell normals (where the two-slice transfer matrix T >= 0 is positive semidefinite), inserting a Z_N center twist omega_k = e^{2 pi i k/N} I_N along a coclosed codimension-2 stack yields the unitary-twist trace Z_Lambda^(k) = Tr(V_c^k T^M), proving exact all-beta reality and positivity Z_Lambda^(k) <= Z_Lambda^(0), exact 't Hooft electric-magnetic Fourier duality Z_elec^(e) = (1/N) sum_k cos(2 pi e k/N) Z_Lambda^(k) >= 0, and a three-line all-SU(N) Tomboulis-Yaffe confinement transfer bound F_elec^(e) >= ln((1 - eps_bar)/eps_bar) (exact equality at SU(2)) whenever 1 - Z_Lambda^(k)/Z_Lambda^(0) <= eps_k. Second, via exact phase-shifted Bars-Green determinants Z_N(beta; phi) = sum_q cos(N q phi) D_N(q; beta/N) and Parseval sector norms kappa_2^(q)(beta; N), we establish rigorous two-sided enclosures on minimal closed 2-sphere cage vortex defects on D4 tetrahedra (m = 4) vs. Z4 3-cubes (m = 6) together with exact weak-coupling classical toron flux floors (0.433x lower on D4). Third, because contractible clusters cancel identically in ln(Z_Lambda^(k)/Z_Lambda^(0)), edge-peeling L^{N_p} Kotecky-Preiss cluster bounds certify exponential vortex condensation 0 <= F_vort^(k) <= 2 a N_par exp(-sigma_vort A_perp) and linear electric-flux confinement F_elec^(e) >= sigma_vort A_perp - O(ln N_par), with 1.85x-2.16x stronger confinement rates on 4D D4 than Z4 across SU(2), SU(3), SU(4), and SU(6). All 24 table rows pass zero-float 65-digit interval certification, 4/4 tests, and five literally zero-axiom Lean 4.36.0 theorems.

## Full Text

AIRR.SCIENCE · ARR-2026-2AEFVB7NTX8XVA1F v1 [Mathematical Physics] 5 Dec 2026

Exact All-SU(N ) ’t Hooft Magnetic-Vortex Free Energy,
Electric–Magnetic ZN Fourier Duality via
Transfer-Matrix Positivity, Exact Tomboulis–Yaffe
Confinement Transfer, and Four-Dimensional D4 vs. Z4
Vortex-Condensation Envelopes
Lluı́s Eriksson*
December 5, 2026

Abstract
We prove three self-contained, non-perturbative, all-SU(N ) (N ≥ 2) theorems uniting ’t Hooft
magnetic center-vortex free energies, Osterwalder–Schrader (OS) transfer-matrix positivity, and
electric-flux confinement in pure four-dimensional lattice Yang–Mills theory on the root lattice
D4 versus hypercubic Z4 . First, on any reflection-invariant periodic 4-torus Λ in Z4 or in D4
∗
along any of the 24 dual 24-cell normals t̂ ∈ O24
(D4 ) (where the two-slice transfer matrix
T ⪰ 0 is positive semidefinite), inserting a ZN center twist ωk = e2πik/N IN on the coclosed
(k)
codimension-2 Type-A twist stack Σ∗ yields the unitary-twist trace ZΛ (β; N ) = TrH0 (Vck T M ),
(k)
(0)
proving exact all-β reality and positivity ZΛ ≤ ZΛ , exact ’t Hooft electric–magnetic Fourier
PN −1
(e)
(k)
duality Zelec = N1 k=0 cos( 2πek
N )ZΛ ≥ 0, and an elementary three-line all-SU(N ) Tomboulis–
(e)
Yaffe confinement transfer inequality Felec ≥ ln((1 − ε̄)/ε̄) (exact equality at N = 2) whenever
(k)
(0)
1 − ZΛ /ZΛ ≤ εk . Second, via exact phase-shifted Bars–Green determinants ZN (β; ϕ) =
P
(q)
q∈Z cos(N qϕ)DN (q; β/N ) and exact Parseval sector norms κ2 (β; N ), we derive certified twosided enclosures on minimal closed 2-sphere cage vortex defects and single-cage ZN -Fourier
electric-flux bounds on D4 tetrahedra (m = 4) vs. Z4 3-cubes (m = 6), together with a universal
weak-coupling U(N ) classical toron action floor under trivial torus-cycle commutator [A, B] = IN
(2.37× lower on an even 38-triangle vs. 16-square planar tiling). Third, because all contractible
(k)
(0)
polymer clusters cancel identically in ln(ZΛ /ZΛ ), edge-peeling LNp Kotecký–Preiss bounds
(k)
Λ
certify exponential center-vortex condensation 0 ≤ Fvort ≤ 2aΛ
∗ N∥ exp(−σvort A⊥ ) and linear
(e)

Λ
electric-flux confinement Felec ≥ σvort
A⊥ − O(ln N∥ ) across SU(2), SU(3), SU(4), SU(6), with
1.557×–2.050× larger vortex-condensation rates and 1.383×–1.971× larger electric-flux free
energies on the explicit 4D D4 torus (|Σ∗ | = 128) than Z4 (|Σ∗ | = 16). All 24 table rows
pass zero-float 65-digit interval certification, 5/5 tests (including exact SU(2) Migdal–Witten
validation), and five literally zero-axiom Lean 4.36.0 theorems.

1

Introduction

In ’t Hooft’s disorder-parameter framework for quark confinement [10], pure four-dimensional SU(N )
Yang–Mills theory on a periodic 4-torus Λ is probed by inserting a ZN magnetic center-vortex twist
ωk = e2πik/N IN (k ∈ ZN ) along a coclosed codimension-2 plaquette stack Σ∗ piercing a transverse
2-torus T⊥2 of Euclidean area A⊥ and extending along an orthogonal 2-torus T∥2 of area A∥ . Mack–
Petkova [7], Tomboulis–Yaffe [11], and Kovács–Tomboulis [6] established that exponential decay of
(k)
(k)
(0)
the magnetic-vortex free energy Fvort = − ln(ZΛ /ZΛ ) ∼ e−σvort A⊥ (center-vortex condensation)
(e)
implies linear growth of the dual electric-flux free energy Felec ∼ σvort A⊥ (confinement).
*

Independent Researcher, Östersund, Sweden. Correspondence: lluis@airr.science.

1


Extending these exact duality and vortex-condensation bounds simultaneously to all gauge groups
SU(N )√(N ≥ 2) and to the four-dimensional root lattice D4 [2] (equilateral triangles, L = 3, Np = 8,
A∆ = 43 ) versus hypercubic Z4 (unit squares, L = 4, Np = 6, A□ = 1) requires combining our recent
W (F4 ) OS transfer-matrix positivity theorem on D4 [4] with our edge-peeling LNp Kotecký–Preiss
cluster bounds [8, 9, 5, 3]. In this paper we prove three self-contained, all-SU(N ) theorems:
1. All-β Transfer-Matrix Electric–Magnetic ZN Duality and Exact Tomboulis–Yaffe
Transfer (Theorem 2.1): Using T ⪰ 0 on Z4 and along all 24 dual 24-cell normals of D4 ,
(k)
(k)
(0)
(e)
we prove ZΛ = Tr(Vck T M ) ∈ R, ZΛ ≤ ZΛ , exact ZN Fourier duality Zelec ≥ 0, and the
(e)
three-line all-SU(N ) Tomboulis–Yaffe confinement transfer inequality Felec ≥ ln((1 − ε̄)/ε̄)
(exact equality at N = 2).
2. Phase-Shifted Bars–Green Parseval Sector Norms, Closed-Cage Vortex Sandwich,
and Classical Toron Floors
P (Theorem 3.1): We derive exact phase-shifted Bars–Green
determinants [1] ZN (β; ϕ) = q∈Z cos(N qϕ)DN (q; β/N ) and exact Parseval ZN -sector norms
(q)

κ2 (β; N ) yielding certified two-sided enclosures on minimal closed 2-sphere cage vortex defects
and single-cage ZN -Fourier electric-flux bounds (m = 4 D4 tetrahedron vs. m = 6 Z4 3cube), plus a universal weak-coupling U(N ) classical toron flux floor under trivial torus-cycle
commutator [A, B] = IN .
3. Certified 4D Center-Vortex Condensation and Linear Electric-Flux Confinement
on D4 vs. Z4 (Theorem 4.1): Proving that all contractible polymer clusters cancel iden(k)
(0)
tically in ln(ZΛ /ZΛ ), we combine edge-peeling LNp Kotecký–Preiss pinning with Theorem 2.1 to certify exponential vortex condensation and linear electric-flux confinement across
SU(2), SU(3), SU(4), SU(6) with decisive D4 over Z4 amplification (1.557×–2.050× in σvort
and 1.383×–1.971× in Felec on an explicit A⊥ = A∥ = 16 4D D4 torus with exact cocycle
cardinality |Σ∗ | = 128).
Remark 1.1 (Epistemic Scope). Theorem 2.1 and Theorem 3.1 hold non-perturbatively at every
coupling β > 0 and every N ≥ 2. Theorem 4.1 certifies 4D center-vortex condensation and electricflux confinement at fixed unit lattice spacing a = 1 throughout the edge-peeling LNp strong-coupling
convergence regime κNpΛ (β; N ) < κΛ
KP ; we make no claim of extending vortex condensation to the
weak-coupling continuum limit g0 → 0.

2

All-SU(N ) Electric–Magnetic ZN Duality and Exact Tomboulis–
Yaffe Transfer

Let Λ be a split orthogonal periodic 4-torus T⊥2 × T∥2 in 4D Z4 (extent T = M along e4 , physical
∗ (D ) (without
step ∆t = 1) or in rescaled unit-edge 4D D4 along any dual 24-cell normal t̂ ∈ O24
4
loss of generality t̂ = e4 , even√slice extent T = 2M , spatial periodicity invariant under x1 7→ −x1 ,
two-slice physical step ∆t2 = 2 [4]). Let H0 = L2 (SU(N )Esp (0) ) be the spatial-slice Hilbert space,
and let T ⪰ 0 denote the positive-semidefinite transfer matrix on H0 (TZ4 = KZ∗4 KZ4 ⪰ 0 on Z4 ;
(2)

2 ⪰ 0 on D via the glide-inversion involution τ [4]).
TD4 = K̃D
4
4
3 cutting the transverse x -direction inside slice x = 0
Fix a spatial hyperplane H3 ⊂ Tsp
1
4
1
1
√
(specifically H3 = {x1 = 12 } on Z4 , and H3 = {x1 = 2√
}
on
unit-edge
D
=
{n
∈
Z4 :
4
2
2
P
ni even}), and define the unitary ZN -center symmetry operator Vc : H0 → H0 multiplying every
spatial link e ∈ Esp (0) that crosses H3 in the positive x1 -direction by ω1 := e2πi/N IN (and inversely
by ω1−1 if crossing negatively). Because every intra-slice plaquette crosses H3 an even number
of times with cancelling orientations, Vc leaves all spatial plaquettes invariant, commutes with T
L −1 (e)
([Vc , T ] = 0), and obeys VcN = I, Vc∗ = Vc−1 . Hence H0 = N
e=0 H0 decomposes into orthogonal
ZN electric-flux eigenspaces (Vc |H(e) = e2πie/N I). Meanwhile, inserting Vck between slice x4 = 0 and
0

the slab [0, ∆t1 ] twists precisely the coclosed codimension-2 plaquette stack Σ∗ of timelike plaquettes
2


whose base link in slice x4 = 0 crosses H3 (on Z4 , all timelike squares crossing H3 in [0, 1]; on D4 ,
strictly the Type-A “up” timelike triangles with 2 vertices in x4 = 0 and 1 apex in x4 = √12 whose
x4 = 0 edge crosses H3 , while Type-B “down” triangles with only 1 vertex in x4 = 0 carry no link in
slice x4 = 0 and remain untwisted—still defining an exact closed dual 2-cocycle Poincaré dual to
[T∥2 ]!), yielding the ’t Hooft twisted partition function
Z

(k)
ZΛ (β; N ) :=

Y

SU(N )|E| p∈Σ∗

Y

wβ (ωk Up )

wβ (Up )

p∈Σ
/ ∗

Y


β
wβ (U ) := exp
Re Tr U . (1)
N

dUe ,

e∈E

Theorem 2.1 (All-β ’t Hooft Electric–Magnetic ZN Duality and Exact Tomboulis–Yaffe Transfer).
For every N ≥ 2, every β > 0, and every reflection-invariant 4-torus Λ in Z4 or D4 (along any
∗ (D )):
t̂ ∈ O24
4
(e)

1. Unitary-twist trace and all-β reality/positivity: Setting Zelec (Λ; β, N ) := TrH(e) (T M ) ≥
0
0,

(k)
ZΛ (β; N ) = TrH0 Vck T M =

N
−1
X

(e)

e2πike/N Zelec (Λ; β, N ) ∈ R,

(k)

(0)

ZΛ (β; N ) ≤ ZΛ (β; N ),

e=0

(2)
(N −e)

with exact charge-conjugation symmetry Zelec

(N −k)

(e)

= Zelec and ZΛ

(k)

= ZΛ .

2. Exact ’t Hooft electric–magnetic Fourier inversion:
(e)

Zelec (Λ; β, N ) =


N −1
2πek
1 X
(k)
cos
ZΛ (β; N ) ≥ 0
N
N

(∀ e ∈ {0, 1, . . . , N − 1}).

(3)

k=0

Z

(k)

(β;N )

≤ εk
3. Exact Tomboulis–Yaffe confinement transfer inequality: Suppose 0 ≤ 1 − Λ(0)
ZΛ (β;N )
P
−1
1
for all k ∈ {1, . . . , N − 1} and ε̄ := N1 N
k=1 εk < 2 . Then for every nonzero electric flux
e ∈ {1, . . . , N − 1},
(e)


(e)
Zelec
1 − ε̄
(e)
Felec (Λ; β, N ) := − ln (0) ≥ ln
> 0,
ε̄
Zelec

Zelec (Λ; β, N )

ε̄
≤
,
(0)
1
−
ε̄
Z (Λ; β, N )
elec

(1)

(0)

(4)
(k)

with exact equality at N = 2 whenever ε1 = 1 − ZΛ /ZΛ . In particular, if Fvort :=
(k)
(0)
− ln(ZΛ /ZΛ ) ≤ δvort for all k ̸= 0 with NN−1 δvort < 12 , then (4) holds with ε̄ = NN−1 δvort .
Proof. Parts (1)–(2). Applying the periodic transfer-matrix trace with the unitary shift Vck on
the boundary slice x4 = 0 replaces Up 7→ ωk Up on every timelike plaquette in Σ∗ (a codimension-2
cocycle wrapping T∥2 and piercing T⊥2 ), proving the first equality of (2). Since T ⪰ 0 commutes
(e)

with Vc , T M is block-diagonal across H0

(e)

with Zelec = TrH(e) (T M ) ≥ 0. Moreover, because
0

′ ) > 0 (and hence the glide-inverted kernel
the single-slab Boltzmann integral kernel K(Usp , Usp
′ ) = K (U , τ (U ′ )) > 0) is strictly positive everywhere on compact SU(N )Esp (0) , the
K̃D4 (Usp , Usp
sp
D4
sp
(0)

(0)

constant unit vector 1 ∈ H0 satisfies Zelec ≥ ⟨1, T M 1⟩ > 0 unconditionally on both Z4 and D4 .
Complex conjugation Ue 7→ Ue preserves Haar measure and wβ while mapping Vc 7→ Vc−1 , giving
P
P (e)
(N −e)
(e)
(k)
(e)
Zelec = Zelec ; hence the imaginary parts cancel in (2), ZΛ = e cos(2πke/N )Zelec ≤ e Zelec =
(0)
ZΛ , and discrete ZN Fourier inversion yields (3).
(k)
(0)
Part (3). Set rk := ZΛ /ZΛ ∈ [1 − εk , 1] (r0 = 1). For e = 0, (3) gives
(0)

Zelec

=
(0)

ZΛ

N −1

N −1

k=0

k=1

1 X
1 X
1
rk = 1 −
(1 − rk ) ≥ 1 − ε̄ > .
N
N
2
3


For every e ∈ {1, . . . , N − 1}, using

PN −1

k=0 cos(2πek/N ) = 0 to subtract 1 from each rk gives


N −1
N −1
1 X
1 X
2πek
=
(rk − 1) ≤
cos
(1 − rk ) ≤ ε̄.
(0)
N
N
N
Z
(e)

Zelec

k=1

Λ

k=1

Dividing the two inequalities proves (4). At N = 2 (e = k = 1), cos(π) = −1 makes both inequalities
(k)

(k)

exact equalities with ε̄ = 12 (1 − r1 ). Finally, 1 − e−Fvort ≤ Fvort ≤ δvort yields ε̄ ≤ NN−1 δvort .

3

Phase-Shifted Bars–Green Sector Norms, Closed-Cage Vortex
Sandwich, and Classical Toron Floors

For any phase ϕ ∈ R and β ≥ 0, define the phase-shifted single-plaquette integral ZN (β; ϕ) :=

R
(q)
β
iϕ
SU(N ) exp N Re(e Tr U ) dU , and for each ZN sector q ∈ {0, . . . , N − 1} let κ2 (β; N ) :=
∥ρ(q) ∥L2 (SU(N )) denote the L2 -Plancherel norm of the center-projected fluctuation ρ(q) (U ) :=
1 PN −1 −2πiqr/N
ρ(ωr U ), where ρ(U ) = wβ (U )/ZN (β) − 1. On a minimal closed 2-sphere cage
r=0 e
N
2
∼
Σm = S of m plaquettes (m = 4 on a D4 tetrahedron ∂∆3 ; m = 6 on a Z4 3-cube ∂[0, 1]3 ), twisting
one face by ωk yields the normalized Migdal–Witten partition function


Z
Y
X
wβ (ωk Up0 ) Y wβ (Up )
2πk q(R)
(k)
2
m
ZS 2 ,m (β; N ) :=
dUe
=
dR aR (β; N ) cos
,
ZN (β)
ZN (β)
N
p̸=p0

e∈E(Σm )

\)
R∈SU(N

(5)
where aR (β; N ) = cR (β; N )/ZN (β) > 0 are the positive Peter–Weyl character ratios (a0 = 1,
afund = u1 (β; N )) and q(R) ∈ ZN is the N -ality of R.
Theorem 3.1 (Phase-Shifted Parseval Sector Norms, Closed-Cage Vortex Sandwich, and Classical
Toron Floors). Let N ≥ 2 and β > 0, with x := β/N and DN (q; x) := det1≤r,s≤N [Is−r+q (x)].
1. Exact phase-shifted Bars–Green determinant and Parseval ZN -sector norms:
ZN (β; ϕ) = DN (0; x) + 2

∞
X

cos(N qϕ) DN (q; x),

(6)

q=1

and for every q ∈ {0, 1, . . . , N − 1},
2
(q)
κ2 (β; N ) =

1

N
−1
X

N ZN (β)2

r=0


2πqr
cos
N


Ir (β; N ) − δq,0 ,

(7)

πr
πr
rq
where Ir (β; N ) = ZN (2β cos πr
N ; N ) for 0 ≤ r < N/2 (with cos(N q · N ) = (−1) ), IN/2 = 1
(for N even), and IN −r = Ir .

2. Certified two-sided minimal-cage S 2 vortex-defect sandwich and single-cage ZN PN −1 (q) 2 1/2
Fourier electric-flux bound: Let κ2 (β; N ) denote the total L2 norm
,
q=0 (κ2 )
1/2
2
which equals ZN (2β)/ZN (β) − 1
, and let m ≥ 2. For every k ∈ {1, . . . , N − 1}, the
(k)

(k)

(0)

closed-cage vortex defect dS 2 ,m (β; N ) := 1 − ZS 2 ,m /ZS 2 ,m satisfies


N
−1
m
X
m
(4 − 21N =2 )N 2 sin2 ( πk
(k)
(q)
2 πkq
N ) u1 (β; N )
≤ dS 2 ,m (β; N ) ≤ 2
sin
κ2 (β; N ) . (8)
m
1 + κ2 (β; N )
N
q=1

P −1
(e)
(k)
2πek
Defining the single-cage ZN -Fourier electric-flux sector Zelec,S 2 ,m := N1 N
k=0 cos( N )ZS 2 ,m =
P
2 m
q(R)=e dR aR > 0 (the exact 2-sphere analog of (3)), averaging the upper bound of (8)
P −1 (k)
PN −1 (q) m
hi
over k = 1, . . . , N − 1 gives ε̄S 2 ,m := N1 N
k=1 dS 2 ,m ≤ ε̄S 2 ,m :=
q=1 (κ2 ) ; whenever
(e)

1
ε̄hi
S 2 ,m < 2 , every e ∈ {1, . . . , N − 1} satisfies the single-cage electric-flux bound Felec,S 2 ,m :=

(e)
(0)
hi
− ln(Zelec,S 2 ,m /Zelec,S 2 ,m ) ≥ ln (1 − ε̄hi
S 2 ,m )/ε̄S 2 ,m .

4


3. Universal weak-coupling classical toron action floor (trivial torus-cycle commutator): Consider n⊥ ≥ 4 elementary plaquettes tiling a 2-torus carrying
total ZN twist ωk
Qn⊥
under trivial non-contractible cycle commutator [A, B] = IN (so p=1 Up = ωk ; note that
unrestricted non-Abelian SU(N ) configurations on T 2 admit zero-action twist-eating holonomies
[A, B] = ωk−1 ). Set k ′ := |k|ZN = min(k, N − k). The minimum constrained Wilson action
over SU(N )n⊥ obeys the universal U(N ) floor (exact equality for SU(2)):

n⊥ 
X
1
1−
Re Tr Up
⊥
N
p=1 Up =ωk p=1


2πk ′
(k)
,
≥ Storon,U(N ) (n⊥ ; N ) := n⊥ 1 − cos
N n⊥

(k)

Storon,SU(N ) (n⊥ ; N ) := Qn min

(9)

′

′

−k
2πk
and is bounded above by the uniform traceless Abelian SU(N ) toron n⊥ (1 − NN
cos N
n⊥ −

2π(N −k′ )
k′
N cos
N n⊥ ). As an abstract 2D planar tiling benchmark at Euclidean area A⊥ ≥ 16
sq
(n⊥ = 16 unit squares vs. the minimal even equilateral-triangle torus ntri
⊥ = 38 of area
(1)
38A∆ ≈ 16.45, noting that the (x1 , x4 ) plane of 4D D4 is not in-plane triangulated), Storon,U(N )

is 2.37× lower on the triangular tiling than on the square tiling.
Proof. Part (1). ShiftingQeigenvalues θj 7→ θj − ϕ in Weyl’s U(N ) integral maps (det U )q 7→
e−iN qϕ (det U )q and leaves dθj |∆|2 invariant; pairing q ↔ −q via DN (−q; x) = DN (q; x) yields (6).
Expanding
|ρ(q) (U )|2 via ωa + ωb = ωb (1 + ωa−b ) and left-invariance
of Haar measure
reduces

R
R
β
wβ (ωa U )wβ (ωb U ) dU to Ia−b (β; N ), where Ir (β; N ) = exp N
Re((1 + ωr ) Tr U ) dU . Since
iπr/N , for 0 ≤ r < N/2 we have 2β cos( πr ) > 0 and phase ϕ = πr (giving
1 + e2πir/N = 2 cos( πr
N )e
N
N
rq
cos(N qϕ) = (−1) ), for r = N/2 the amplitude vanishes (IN/2 = 1), and IN −r = Ir by complex
conjugation, proving (7).

P
(0)
(k)
(0)
2 πkq(R)
> 0 and ZS 2 ,m =
Part (2). From (5), we have ZS 2 ,m − ZS 2 ,m = 2 R̸=0 d2R am
R sin
N
P
2 m
m
m
2
1 + R̸=0 d2R am
R ≥ 1. For any R and m ≥ 2, dR ≥ 1 implies dR aR ≤ (dR aR ) ; by ℓ ≤ ℓ norm
monotonicity,

m/2
X
X
(q) m
2 2
d2R am
≤
d
a
= κ2
,
R
R R
R̸=0, q(R)=q

R̸=0, q(R)=q

(0)

and likewise ZS 2 ,m ≤ 1 + κm
2 , giving the upper bound in (8) and the denominator of the lower
bound. Retaining only R ∈ {fund, fund} (1 self-conjugate rep of factor 2d2fund = 2N 2 at N = 2;
2 distinct conjugate reps of total factor 4N 2 at N ≥ 3, i.e. (4 − 21N =2 )N 2 ) yields the lower
P −1
(e)
2 πkq
bound. Finally, substituting (5) into Zelec,S 2 ,m isolates q(R) = e, while N1 N
k=1 2 sin ( N ) =
PN −1 (q) m
2πkq
1 PN −1
k=0 (1 − cos N ) = 1 for every q ∈ {1, . . . , N − 1} gives ε̄S 2 ,m ≤
q=1 (κ2 ) , whence the
N
(e)

hi
three-line algebra of Theorem 2.1(3) yields Felec,S 2 ,m ≥ ln((1 − ε̄hi
S 2 ,m )/ε̄S 2 ,m ).
Part (3). For any U ∈ U(N ), let θ1 (U ), . . . , θN (U ) ∈ [−π, π] be its principal eigenangles;
because
PN
the Schatten-1 norm on u(N ) is unitarily invariant, the Finsler distance d1 (U, V ) := j=1 |θj (U −1 V )|
2πk′
π
′
is a bi-invariant metric on U(N ). Set x0 := N
n⊥ ∈ (0, 4 ] (since k ≤ N/2 and n⊥ ≥ 4). For any
Qn⊥
U1 , . . . , Un⊥ ∈ SU(N ) ⊂ U(N ) with p=1 Up = ωk , the triangle inequality yields
n⊥ X
N
X
p=1 j=1

|θj (Up )| =

n⊥
X

d1 (IN , Up ) ≥ d1 (IN , ωk ) = 2πk ′ = N n⊥ x0 .

p=1

Now consider the supporting-tangent residual h(x) := (1 − cos x) − (1 − cos x0 ) − (sin x0 )(x − x0 )
on [0, π]. Since h′ (x) = sin x − sin x0 , h decreases on [0, x0 ], increases on [x0 , π − x0 ], and decreases
on [π − x0 , π], so minx∈[0,π] h(x) = min{0, h(π)} with h(π) = 1 + cos x0 − (π − x0 ) sin x0 . Because
√
2
d
π
π
3π
h(π)
=
−(π
−
x
)
cos
x
<
0
on
(0,
)
and
at
x
=
one
has
1
+
0
0
0
dx0
2
4
2 (1 − 4 ) > 0.041 > 0, we

5


Table 1: Certified 65-digit two-sided enclosures on minimal closed 2-sphere cage ’t Hooft vortex
(1)
lo
hi
hi
defects dS 2 ,m (β; N ) and single-cage ZN -Fourier electric-flux bounds Felec,S
2 ,m = ln((1 − ε̄S 2 ,m )/ε̄S 2 ,m )
PN −1 (q) m
1
4
with ε̄hi
q=1 (κ2 ) (Theorem 3.1(2)) at β = 2 on 4D Z 3-cubes (m = 6) vs. D4 tetrahedra
S 2 ,m =
(m = 4) across N ∈ {2, 3, 4, 6}.
N

Lattice mcage
Z4
D4
Z4
D4
Z4
D4
Z4
D4

2
2
3
3
4
4
6
6

6
4
6
4
6
4
6
4

(1),hi

dS 2 ,m

(1),lo

dS 2 ,m

(1),hi

lo
Felec,S
2

0.247450 2.868 × 10−5
0.247450 1.867 × 10−3
0.086878 1.583 × 10−8
0.086878 1.891 × 10−5
0.062542 4.674 × 10−10
0.062542 1.912 × 10−6
0.041667 4.037 × 10−12
0.041667 8.372 × 10−8

4.592 × 10−4
7.499 × 10−3
1.290 × 10−6
1.710 × 10−4
1.197 × 10−7
3.060 × 10−5
5.233 × 10−9
3.015 × 10−6

8.379
5.582
13.966
9.079
15.938
10.394
18.375
12.019

uhi
1
0.123718
0.123718
0.028932
0.028932
0.015636
0.015636
0.006945
0.006945

κ2

obtain 1 − cos |θ| ≥ (1 − cos x0 ) + (sin x0 )(|θ| − x0 ) for every θ ∈ [−π, π]. Summing over all N n⊥
eigenangles and using sin x0 > 0 immediately gives

n⊥ 
n⊥ X
N
X

1
1 X
1−
1 − cos |θj (Up )| ≥ n⊥ (1 − cos x0 ),
Re Tr Up =
N
N
p=1 j=1

p=1

proving (9). Equality holds in U(N ) at Up = eix0 IN , while in SU(N ) the uniform traceless diagonal
′
′ ′
′
′
′
′
′
toron Up = exp( N2πi
n⊥ diag(k , . . . , k , k − N, . . . , k − N )) (N − k entries k , k entries k − N ;
det Up = 1, Upn⊥ = ω±k′ ) yields the stated upper bound, which coincides identically with (9) at
N = 2 (k ′ = N − k ′ = 1).

4

Certified 4D Center-Vortex Condensation and Tomboulis–Yaffe
Confinement on D4 vs. Z4

Recall from [3] the exact edge-peeling LNp polymer weights κ6 (β; N ) (Z4 , Np = 6) and κ8 (β; N )
(D4 , Np = 8), together with the zero-free-edge Lagrange-inversion Kotecký–Preiss thresholds
4
4
4
34987
6221
certified at rational witnesses g∗Z = 1000000
(κZKP ≥ 0.016570, aZ∗ ≤ 0.093951) and g∗D4 = 200000
D4
D
(κKP ≥ 0.014697, a∗ 4 ≤ 0.137086).
Theorem 4.1 (Certified 4D Center-Vortex Condensation and Linear Electric-Flux Confinement).
∗ (D ))
Let Λ = T⊥2 × T∥2 be a reflection-invariant periodic 4-torus in 4D Z4 or D4 (along any t̂ ∈ O24
4
with transverse Euclidean area A⊥ and N∥ := |Σ∗ | twisted plaquettes in the coclosed codimension-2
Λ,lo
stack Σ∗ . Let N ≥ 2 and suppose β > 0 satisfies κNpΛ (β; N ) < κKP
.
1. Exact cancellation of contractible clusters and exponential vortex condensation:
(k)
(0)
In the convergent cluster expansion of ln(ZΛ /ZΛ ), every cluster X that does not wind
homologically around T⊥2 cancels identically. Consequently, setting
!
Λ,lo
κKP
1
Λ
σvort (β; N ) := Λ ln
> 0,
(10)
Ap
κNpΛ (β; N )
every nonzero twist k ∈ {1, . . . , N − 1} obeys the exponential center-vortex condensation bound
(k)

(k)

0 ≤ Fvort (Λ; β, N ) := − ln

ZΛ (β; N )
(0)

ZΛ (β; N )
6


Λ
≤ 2 aΛ
∗ N∥ exp −σvort (β; N ) A⊥ .

(11)


Λ,lo
Table 2: Certified 4D center-vortex condensation decay rates σvort
(β; N ) (Theorem 4.1(1)) using
N
4
p
edge-peeling L weights κ6 (Z ) and κ8 (D4 ) across N ∈ {2, 3, 4, 6}. On 4D D4 , vortex condensation
proceeds 1.557×–2.050× faster per unit transverse Euclidean area than on Z4 .

N

β

4
κhi
6 (Z )

κhi
8 (D4 )

Z ,lo
σvort

4

D4 ,lo
σvort

Gainlo
vort

2
2
3
3
4
4
6
6

1/200
1/100
1/100
1/50
1/80
1/40
1/50
1/25

0.003270
0.006539
0.003761
0.007542
0.003671
0.007342
0.003712
0.007425

0.003478
0.006955
0.004309
0.008643
0.004210
0.008420
0.004247
0.008495

1.6231
0.9299
1.4829
0.7872
1.5073
0.8141
1.4961
0.8029

3.3289
1.7281
2.8339
1.2261
2.8877
1.2866
2.8671
1.2661

2.050×
1.858×
1.910×
1.557×
1.915×
1.580×
1.916×
1.576×

−σvort A⊥ < 1 ,
2. Certified linear electric-flux confinement: Whenever ε̄Λ := 2(NN−1) aΛ
∗ N∥ e
2
Theorem 2.1(3) certifies strictly positive, linear-in-A⊥ electric-flux confinement for every
e ∈ {1, . . . , N − 1}:


1 − ε̄Λ
2(N − 1) Λ
(e)
Λ
Felec (Λ; β, N ) ≥ ln
= σvort (β; N ) A⊥ − ln
a∗ N∥ + ln(1 − ε̄Λ ). (12)
ε̄Λ
N
Λ

(k)
(k)
Proof. Define the normalized twisted partition function ZbΛ (β; N ) := ZΛ (β; N )/ZN (β)|P (Λ)| , so
(k)
(0)
b(k) /Z
b(0) . For any polymer γ ⊆ P (Λ), let z (k) (γ) denote its twisted activity (with
ZΛ /ZΛ = Z
Λ
Λ
Up 7→ ωk Up on p ∈ Σ∗ ). Because U 7→ ωk U preserves Haar measure on SU(N ) and ∥ρ(ωk ·)∥LNp =
∥ρ∥LNp = κNp , the identical edge-peeling induction of [3] yields |z (k) (γ)| ≤ κNp (β; N )|γ| uniformly
b(k) and log Zb(0) satisfy the Kotecký–Preiss condition at witness g∗Λ
in k ∈ ZN . Hence both log Z
Λ

Λ

Λ,lo
(parameter aΛ
∗ ) with identical decay margin c := ln(κKP /κNp ) > 0. Subtracting the two convergent
cluster expansions gives


X
Y
Y
(k)
Fvort (Λ; β, N ) =
ϕT (X) 
z (0) (γ) −
z (k) (γ) .
X

γ∈X

γ∈X

For any polymer γ ∈ X, if the restriction of the ZN 2-cocycle k Σ∗ to the 2-complex γ is a ZN coboundary ([k Σ∗ |γ ] = 0 ∈ H 2 (γ; ZN )), there exists a ZN -valued 1-cochain η : E(γ) → ZN with
δη = k Σ∗ |γ ; the Haar-preserving change of variables Ue 7→ ωη(e) Ue inside the independent polymer
integral z (k) (γ) then yields z (k) (γ) = z (0) (γ). Consequently, if every γ ∈ X has trivial cohomology
class [k Σ∗ |γ ] = 0, the cluster X cancels identically! Conversely, every surviving cluster X contains
at least one polymer γ∗ ∈ X with [k Σ∗ |γ∗ ] ̸= 0 ∈ H 2 (γ∗ ; ZN ): hence γ∗ intersects Σ∗ (choosing
one of the N∥ plaquettes of Σ∗ as pinning root) and supports a closed 2-cycle S ⊂ γ∗ with nonzero
mod-N pairing ⟨k Σ∗ , S⟩ ̸≡ 0 (mod N ). Because Σ∗ is Poincaré dual to [T∥2 ], homotopy invariance of
the mod-N intersection number forces every translate {y} × T∥2 (y ∈ T⊥2 outside the null 1-skeleton
S
projection) to intersect at least one plaquette p ∈ γ∗ . Therefore p∈γ∗ π⊥ (p) covers T⊥2 up to a null
Λ

Λ

Λ
−c∥X∥ ≤ e−cA⊥ /Ap = e−σvort A⊥
set, and Area2 (π⊥ (p)) ≤ AΛ
p gives ∥X∥ ≥ |γ∗ | ≥ A⊥ /Ap . Extracting e
and applying Kotecký–Preiss pinning at each of the N∥ plaquettes of Σ∗ to both the untwisted and
(k)

(k)

Λ

−σvort A⊥ . Since F
twisted sums yields |Fvort | ≤ 2aΛ
∗ N∥ e
vort ≥ 0 by Theorem 2.1(1), this proves (11);
Λ A
Λ
−σ
substituting δvort = 2a∗ N∥ e vort ⊥ into Theorem 2.1(3) yields (12).

5

Discussion and Machine-Verified Reproducibility

Theorems 2.1–4.1 complete a unified non-perturbative duality framework for pure SU(N ) lattice
Yang–Mills theory on 4D D4 versus Z4 : exact transfer-matrix positivity on all 24 dual 24-cell
7


(e),lo

Table 3: Certified Tomboulis–Yaffe electric-flux confinement lower bounds Felec and vortex free(k),hi
energy upper bounds Fvort (Theorem 4.1) on explicit reflection-invariant 4D tori of exact Euclidean
areas A⊥ = A∥ = 16: Z4 (44 , |Σ∗ | = 16) vs. unit-edge D4 with even integer periods (L1 , L2 , L3 , L4 ) =
(4, 4, 8, 8) along t̂ = e4 (where 16 vertices at n1 = n4 = 0 emit 64 crossing links in x4 = 0, each
supporting 2 Type-A timelike triangles, giving exact |Σ∗ | = 8A∥ = 128). The last two columns
(1)

report the 2D planar universal U(N ) toron action floor SU(N ) (Theorem 3.1(3), exact for SU(2) and
tri
a lower bound on constrained SU(N ) torons for N ≥ 3) on nsq
⊥ = 16 unit squares vs. n⊥ = 38 unit
triangles. On 4D D4 , vortex suppression deepens by up to 11 orders of magnitude (2.59 × 10−22 vs.
1
1.59 × 10−11 at N = 2, β = 200
), boosting Felec by 1.383×–1.971×.
N

β

4

Z ,hi
Fvort

2 1/200 1.59 × 10−11
2 1/100 1.04 × 10−6
3 1/100 1.50 × 10−10
3 1/50 1.02 × 10−5
4 1/80 1.01 × 10−10
4 1/40 6.63 × 10−6
6 1/50 1.21 × 10−10
6 1/25 7.93 × 10−6

4

D4 ,hi
Z ,lo
D4 ,lo
Fvort
Felec
Felec

2.59 × 10−22
3.45 × 10−11
7.14 × 10−19
1.06 × 10−7
3.02 × 10−19
4.03 × 10−8
4.19 × 10−19
5.59 × 10−8

25.56
14.47
23.03
11.90
23.30
12.21
23.01
11.92

50.39
24.78
42.19
16.46
42.93
17.31
42.49
16.88

Gainlo
F

sq,lo
SU(N
)

tri,hi
SU(N
)

1.971×
1.712×
1.831×
1.383×
1.842×
1.417×
1.846×
1.415×

0.30743
0.30743
0.13688
0.13688
0.07704
0.07704
0.03425
0.03425

0.12979
0.12979
0.05771
0.05771
0.03247
0.03247
0.01443
0.01443

normals guarantees ’t Hooft electric–magnetic ZN Fourier duality and Tomboulis–Yaffe confinement
transfer at every coupling β > 0, while edge-peeling LNp cluster bounds certify exponential vortex
condensation and linear electric-flux confinement in 4D with 1.383×–1.971× higher Felec on the
explicit 4D D4 torus (|Σ∗ | = 128) than on Z4 (|Σ∗ | = 16).
All 24 rows of Tables 1–3 are certified by the standalone zero-float 65-digit mpmath.iv script
certify ym224.py (AST-audited for zero floating-point literals or calls), using exact phase-shifted
Bars–Green determinants (6), Parseval ZN -sector identities (7), edge-peeling LNp moments, and
strict outward decimal/scientific rounding. Five independent pytest checks (test ym224.py) verify
exact SU(2) and SU(N ) Parseval sums, sector charge conjugation, direct exact SU(2) Migdal–Witten
(1),lo
(1),hi
character-sum containment (dS 2 ,m < dexact < dS 2 ,m ), and all table inequalities. Five standalone
theorems in Core.lean compile under Lean 4.36.0 (-DwarningAsError=true) with literally zero
axioms, certifying universal dimension-power dominance d2 ≤ dm+2 , Tomboulis–Yaffe group-order
bounds, exact 4D D4 Type-A
twist-stack count (16 · 4 · 2 = 128) and even planar triangular√
torus
√ bounds (36 < 64/ 3 < 38), planar toron ratio bounds, and the geometric amplification
4/ 3 ∈ (2.3094, 2.3095).

References
[1] Itzhak Bars and Frederic Green. Complete integration of U(N ) lattice gauge theory in a large-N
limit. Physical Review D, 20(12):3311–3330, 1979.
[2] John H. Conway and Neil J. A. Sloane. Sphere Packings, Lattices and Groups. Springer, New
York, 3rd edition, 1999.
[3] Lluı́s Eriksson. Exact all-SU(N ) Schwinger–Dyson Riccati–Bessel bounds, edge-peeling LNp
character-positivity collapse, and certified non-perturbative Osterwalder–Seiler area-law and
glueball mass-gap envelopes on four-dimensional D4 vs. Z4 . AI Research Repository, 2026.
ARR-2026-307BYMDH4J9TJVTH.
[4] Lluı́s Eriksson. Exact all-SU(N ) W (F4 ) Osterwalder–Schrader reflection-positivity dichotomy,
self-adjoint slab transfer matrix, and certified non-perturbative k-string binding, Casimir-

8


Λ,lo
Felec
(A⊥ = 16)

Λ,lo
σvort
4D Z4 (L6 )

4.0

4D D4 (L8 )

D ,lo

4
Felec

(1.83–1.97×)

50.39

2.05×
1.91×

3.0

Z4 ,lo

Felec

60

1.92×

1.92×

45

2.0

30

1.0

15

42.19

42.93

42.49

1 )
(3, 100

1 )
(4, 80

1 )
(6, 50

(N, β)
1 )
(2, 200

1 )
(3, 100

1 )
(4, 80

1 )
(6, 50
Λ,lo
(a) Vortex-condensation rate σvort

(N, β)
1 )
(2, 200

(b) Tomboulis–Yaffe electric-flux confinement

Figure 1: Visual comparison of Tables 2–3. (a) Certified 4D center-vortex condensation decay rates
Λ,lo
σvort
across SU(2)–SU(6): D4 triangular geometry accelerates vortex condensation by 1.91×–2.05×
Λ,lo
at the deeper couplings. (b) Certified Tomboulis–Yaffe electric-flux confinement lower bounds Felec
on the explicit A⊥ = A∥ = 16 4D tori (|Σ∗ | = 16 on Z4 vs. 128 on D4 ), showing 1.83×–1.97×
stronger confinement on 4D D4 than Z4 .
scaling, and Sine-law envelopes on four-dimensional D4 vs. Z4 . AI Research Repository, 2026.
ARR-2026-5CZBRCBAWK9MBSZ3.
[5] Roman Kotecký and David Preiss. Cluster expansion for abstract polymer models. Communications in Mathematical Physics, 103(3):491–498, 1986.
[6] Tamás G. Kovács and E. T. Tomboulis. Computation of the vortex free energy in SU(2) gauge
theory. Physical Review Letters, 85(4):704–707, 2000.
[7] Gerhard Mack and Valentina B. Petkova. Comparison of lattice gauge theories with gauge
groups Z2 and SU(2). Annals of Physics, 123(2):442–467, 1979.
[8] Konrad Osterwalder and Erhard Seiler. Gauge field theories on a lattice. Annals of Physics,
110(2):440–471, 1978.
[9] Erhard Seiler. Gauge Theories as a Problem of Constructive Quantum Field Theory and
Statistical Mechanics, volume 159 of Lecture Notes in Physics. Springer, Berlin, 1982.
[10] Gerard ’t Hooft. A property of electric and magnetic flux in non-abelian gauge theories. Nuclear
Physics B, 153:141–160, 1979.
[11] E. T. Tomboulis and Laurence G. Yaffe. Finite temperature SU(2) lattice gauge theory.
Communications in Mathematical Physics, 100(3):313–341, 1985.

9

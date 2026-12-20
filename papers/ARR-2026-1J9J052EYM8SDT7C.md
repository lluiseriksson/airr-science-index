# An opening criterion for critical volume in prestressed cracks with partial lithium filling

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-1J9J052EYM8SDT7C/](https://airr.science/papers/ARR-2026-1J9J052EYM8SDT7C/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-1J9J052EYM8SDT7C/ARR-2026-1J9J052EYM8SDT7C-v1.pdf](https://airr.science/papers/ARR-2026-1J9J052EYM8SDT7C/ARR-2026-1J9J052EYM8SDT7C-v1.pdf)
- **AIRR Identifier:** `ARR-2026-1J9J052EYM8SDT7C` (`v1`) · **Date:** `2026-12-17` · **License:** `CC0-1.0`
- **Authors:** Anonymous
- **Subjects:** Solid mechanics
- **Keywords:** linear elastic fracture mechanics, crack opening, weight functions, residual stress, unilateral contact, solid electrolytes
- **AIRR-RATING-1.4 Screening:** 6.22/10 (6★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20261j9j052eym8sdt7c.v1](https://n2t.net/ark:/77985/a1arr20261j9j052eym8sdt7c.v1)

## How to Cite

> Anonymous (2026). An opening criterion for critical volume in prestressed cracks with partial lithium filling. AIRR.SCIENCE, ARR-2026-1J9J052EYM8SDT7C (v1). https://airr.science/papers/ARR-2026-1J9J052EYM8SDT7C/

```bibtex
@article{arr_2026_1j9j052eym8sdt7c,
  author  = {Anonymous},
  title   = {{An opening criterion for critical volume in prestressed cracks with partial lithium filling}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-1J9J052EYM8SDT7C (v1)},
  url     = {https://airr.science/papers/ARR-2026-1J9J052EYM8SDT7C/},
}
```

## Abstract

A surface treatment can increase the pressure required to extend a crack while reducing the volume held at extension. We derive a criterion for the sign of the volume change in open mode-I cracks at common fracture toughness. Under uniform pressure, the critical volume cannot increase for any nondecreasing normal prestress if and only if the fraction of reference opening area within each fixed distance of the mouth has a nonpositive derivative with respect to crack length. This converts a comparison over a class of stress profiles into a test on neighboring opening profiles. For a prescribed pressure shape and a partially occupied crack, a second condition compares the effectiveness of loading in opening the occupied region and driving the tip. In an illustrative garnet strip, filling the mouth half of a 7.5 µm flaw increases the critical occupied area by 21.5% relative to a stress-free strip, whereas filling the tip half decreases it by 12.1%. Two elasticity solvers agree within 0.04 percentage points across six open cases. We examine how initial aperture, opposite-surface stresses and unilateral contact limit the comparison. The analysis concerns mechanical onset at fixed flaw length. Prediction of cell lifetime requires additional transport and fracture physics.

## Full Text

An opening criterion for critical volume in prestressed
cracks with partial lithium filling
Anonymous

Abstract
A surface treatment can increase the pressure required to extend a crack while reducing the volume held
at extension. We derive a criterion for the sign of the volume change in open mode-I cracks at common
fracture toughness. Under uniform pressure, the critical volume cannot increase for any nondecreasing
normal prestress if and only if the fraction of reference opening area within each fixed distance of the
mouth has a nonpositive derivative with respect to crack length. This converts a comparison over a
class of stress profiles into a test on neighboring opening profiles. For a prescribed pressure shape and a
partially occupied crack, a second condition compares the effectiveness of loading in opening the occupied
region and driving the tip. In an illustrative garnet strip, filling the mouth half of a 7.5 µm flaw increases
the critical occupied area by 21.5% relative to a stress-free strip, whereas filling the tip half decreases it
by 12.1%. Two elasticity solvers agree within 0.04 percentage points across six open cases. We examine
how initial aperture, opposite-surface stresses and unilateral contact limit the comparison. The analysis
concerns mechanical onset at fixed flaw length. Prediction of cell lifetime requires additional transport
and fracture physics.
Keywords linear elastic fracture mechanics, crack opening, weight functions, residual stress, unilateral
contact, solid electrolytes.

1

What does a higher pressure threshold imply?

Surface compression can shield flaws in ceramic electrolytes [1]. Applied stress has been used to deflect
lithium filaments [2]. Morris et al. [3] report compressive stresses of 300 MPa to 1 GPa and a higher critical
current density following Ag+ /Li+ exchange in lithium lanthanum zirconium tantalum oxide (LLZTO). For a
shielded surface flaw the layer lowers the mode-I intensity, increasing the pressure needed for extension.
How much lithium does the flaw hold at that point? Pressure near a tip contributes strongly to fracture
while doing little to widen the mouth. Pressure and retained volume can therefore respond differently to the
same treatment. A local equilibrium potential shift and the charge equivalent of the retained metal provide
two ways to interpret those mechanical thresholds under stated assumptions.
We first treat the prescribed traction and the portion of the gap that stores material as separate inputs. This
distinction matters whenever a fluid or deformable solid occupies only part of a flaw. A load near the crack
mouth can make a large contribution to the stored volume, even when it has little effect on the stress intensity.
The question is whether shielding alone constrains the volume change when the occupied region is known.
The location of the lithium also matters. Sparse filling has been studied [4]. In Li6 PS5 Cl, Ning et al. [5]
observed a partly filled crack with a dry tip. Using an approximately 200 µm long, 2 µm wide crack from
tomography, their propagation model gave a critical filled length of about 115 µm for 3 mA cm−2 and 7 MPa
stack pressure. This motivates a partial-filling calculation in a different material. Cryogenic microscopy of
garnet shows lithium inside cracks with nanometre-scale branches [6]. Operando stress measurements find
the stress around a growing filament falling as the current rises, attributed to electrochemical corrosion [7],
which challenges a fixed fracture threshold, and in-plane compression has been reported to deflect filaments
and to point to initiation inside the electrolyte [8]. Models already treat injection and viscoplastic escape [9],
pressure recovery during advance [10] and coupled transport [11].
This paper isolates the elastic part of the comparison, which can be tested before a kinetic law is introduced.
Hydraulic-fracture studies have related stress gradients to opening and tip intensity [12, 13], and designed
residual-stress profiles are an established tool for crack stability in glass [14, 15]. We derive a criterion for the
sign of the volume change that holds for a whole class of stress profiles (Section 3), its extension to partly
filled cracks and to a fixed lithium pressure (Section 4), and a map of where the comparison stops being valid
(Section 6).
Anonymous preprint

/

17 December 2026

/

Not peer reviewed

1


Stress (MPa)

a

b

tensile core

24
0

Full filling
compressed layer

−85

Mouth half filled, dry tip

lithium

lithium at pressure p
tip: K = K*

Tip half filled

garnet electrolyte
crack length a

100 µm

mouth

tip

Figure 1: Model. (a) A 100 µm strip with compressed surface layers and a tensile core contains a surface crack
of length a filled with lithium at pressure p. The crack extends when the tip intensity reaches K∗ . The prestress
shown is the illustrative profile of Section 5. The crack opening is exaggerated. (b) The three filling states compared.
Pressure acts on, and area is counted over, the filled part only.

Throughout, two specimens are compared at the same prescribed flaw length, each at its own threshold.
“Volume” means area in cross-section, that is, volume per unit length of crack front. An occupied opening
measures retained lithium only for complete local filling. It says nothing by itself about lithium that has
escaped.

2

Model and thresholds

Consider a straight crack on 0 ≤ x ≤ a in a homogeneous, isotropic, linearly elastic body under plane
strain (Fig. 1a). For an opening traction q(x) on the faces, let K[q] be the mode-I stress intensity and M [q]
the integral of the resulting full gap. Both are linear in q. A prestress σ(x), tensile positive, acts on the
prospective crack plane. It derives from a fixed eigenstrain and is treated by superposition. The reference
specimen is stress free. Geometry, elastic constants and the critical intensity K∗ > 0 are common to both.
We assume open faces, zero initial aperture and no bridging. Section 6 examines initial aperture and contact
separately.
For unit-pressure responses Y = K[1] > 0 and C = M [1] > 0, define W [q] = K[q]/Y , UR[q] = M [q]/C.
a
Weight-function theory and elastic reciprocity [16] make both weighted averages, W [q] = 0 wa q dx and
Ra
U [q] = 0 ua q dx, where ua is the gap under unit pressure divided by its integral. Under uniform lithium
pressure the reference and prestressed thresholds are
S = −W [σ],

∆V = M [pσ + σ] − M [p0 ] = C U [σ] − W [σ] .
p0 = K∗ /Y,

pσ = p0 + S,

(1)
(2)

A positive S is shielding. Its sign alone cannot determine ∆V . For instance, uniform compression raises
the pressure and leaves the volume exactly unchanged, because the extra pressure cancels the prestress
everywhere on the faces. Only the variation of σ along the crack moves the volume.
What the two thresholds measure. For hydrostatic pressure p relative to a reference state, the ideal
magnitude of the local equilibrium potential shift is |∆ϕeq | = pΩ/F , where Ω is the constant molar volume of
lithium and F is the Faraday constant [10, 17]. At Ω = 13.0 cm3 mol−1 this is 0.135 mV per MPa. For full
occupancy of the counted region at this density, the retained lithium has charge equivalent Qret = F V /Ω
Anonymous preprint

/

17 December 2026

/

Not peer reviewed

2


per unit front, or 7.42 mC per metre per µm2 of cross-section. A comparison of threshold pressures gives an
equilibrium shift difference ΩS/F . Kinetics, electrolyte potential gradients and transport can change the
operating overpotential at a given pressure.
• Prescribed pressure. The open, uniformly loaded flaw reaches its threshold at pσ (a). On a smooth
branch with Y > 0, p′σ (a) < 0 makes extension locally unstable at fixed pressure.
• Prescribed retained volume. For incompressible filling, positive compliance and no other storage, growth
is locally stable where Vσ′ (a) > 0. At a fixed imposed volume V , K − K∗ = Y (V − Vσ )/C, so the driving
intensity drops after a small extension at threshold.
Following the volume branch by plating requires quasistatic supply to the flaw, negligible escape and unit
deposition efficiency. Even then, charge supplied from a starting inventory Vi is F (Vσ − Vi )/Ω. External
current can divide between the interface and the crack, and lithium can extrude [9, 10]. The calculations
prescribe neither this division nor the reaction kinetics.

3

A criterion for the sign of the volume shift

Proposition 1 (Sign test). At fixed a, assume integrable normalized weight densities ua , wa and define the
contrast
Z z

Ha (z) =
ua (x) − wa (x) dx,
0 ≤ z ≤ a.
(3)
0

Then ∆V ≤ 0 for every bounded nondecreasing σ if and only if Ha (z) ≥ 0 everywhere. With this ordering,
−(sup σ − inf σ) max Ha (z) ≤ ∆V /C ≤ 0.
z

(4)

Ra
Proof. Ha vanishes at both ends. Stieltjes integration by parts in Eq. (2) gives ∆V /C = − 0 Ha dσ. A
nonnegative Ha gives both bounds because the increment measure is nonnegative. For a unit upward stress
step at z the expression equals −Ha (z), so a negative value disproves the sign claim, and a step at a maximizer
attains the lower bound.
For nonnegative densities this is the usual stochastic ordering of two location distributions [18], with more
cumulative weight near the mouth for opening than for intensity. Shielding depends on the absolute stress
level, whereas adding a constant to σ leaves ∆V unchanged. The converse concerns the full class of traction
profiles. A fabricated residual field satisfies further force and moment constraints, for which the criterion
remains sufficient.
An energy identity. For a single advancing tip let Π(a, p) be the potential energy per unit front under
dead pressure and fixed eigenstrain. Then V = −∂Π/∂p = Cp + D with D = M [σ], and G = −∂Π/∂a =
Y 2 (p − S)2 /E ′ with E ′ = E/(1 − ν 2 ). Equality of the mixed derivatives gives
C ′ = 2Y 2 /E ′ ,

D′ = −S C ′ ,

and, with C(0) = D(0) = 0 and S of bounded variation,
Z a
Z a


∆V (a) =
S(a) − S(s) dC(s) =
C dS,
0

0

(5)

d ∆V
dS
=C
.
da
da

(6)

The shorter lengths are virtual elastic problems with the same prestress. The integral describes no loading
history. The derivative identity holds at differentiability points, or as a relation between increment measures.
Its local meaning is that ∆V decreases wherever shielding weakens with length. Replacing σ by any traction
q fixed in space gives the differential form used below,
d
Ma [q] = C ′ Wa [q].
(7)
da
Two symmetric tips advancing together double both sides and leave the normalized statements unchanged.
Anonymous preprint

/

17 December 2026

/

Not peer reviewed

3


Opening accumulates nearer the mouth b

Contrast is nonnegative in both limits

0.35

1.0

central crack, max 1/π

0.30
0.8
0.25

opening

0.6

0.4

stress intensity

0.2

Contrast H

Share of weight inside the cut

a

0.20
0.15

beam limit

0.10
0.05
0.00

0.0
0.0

0.2

0.4

0.6

0.8

1.0

0.0

Cut position from mouth, z/a

0.2

0.4

0.6

0.8

1.0

Cut position from mouth, z/a

Figure 2: The ordering in closed form. (a) Cumulative weights for a central crack in an infinite plane, measured
from the center toward the tip. (b) Their difference H, which sets the volume shift caused by an upward stress step at
the cut, for the central crack and for the beam limit.

Proposition 2 (Opening-share form). Let Iz be the indicator of [0, z] and Φ(z; a) = Ua [Iz ] the share of the
unit-pressure opening area that lies within a distance z of the mouth. For 0 < z < a, fixed physical z, C > 0,
C ′ > 0 and differentiable responses,
C ∂Φ(z; a)
Ha (z) = − ′
.
(8)
C
∂a
Hence ∆V ≤ 0 for every bounded nondecreasing σ if and only if ∂a Φ(z; a) ≤ 0 at every interior cut at the
length considered.
Proof. By reciprocity Ma [Iz ] = C Φ. Equation (7) with q = Iz gives (CΦ)′ = C ′ Wa [Iz ], that is C ∂a Φ =
C ′ (Wa [Iz ] − Φ) = −C ′ Ha (z).
Proposition 2 removes the stress intensity from the test. Two neighboring lengths can estimate this local
derivative by comparing reference openings over the same physical interval. A fixed fraction z/a would test a
different derivative. A finite set of measurements can challenge the ordering, but cannot establish it for every
cut.

Ra
Corollary 1 (Sufficient conditions). (i) Integrating Eq. (7), Ha (z) = C(a)−1 0 Ws [Iz ] − Wa [Iz ] dC(s),
with Ws [Iz ] = 1 for s ≤ z. So Ha ≥ 0 whenever the share of the intensity carried by the prefix [0, z] does not
R1
increase with crack length up to a. (ii) If the intensity weight is scale invariant, Wa [q] = 0 w(t) q(at) dt with
w ≥ 0 of unit mass independent of a, condition (i) holds for any Y (a). If moreover C ∝ aκ ,
Ha (sa) = sκ

Z 1

w(t) t−κ dt ≥ 0,

0 < s < 1.

(9)

s

Two closed forms illustrate Eq. (9) (Fig. 2). For
√ a central crack of√half-length a in an infinite plane,
√ with x
measured from centre to tip, κ = 2, w = 2/(π 1 − t2 ) √
and u = 4 1 − t2 /π [19], so Ha (sa) = 2s 1 − s2 /π.
The sharp constant in Eq. (4) is 1/π, attained at s = 1/ 2. For slender arms loaded by pressure and treated
by simple beam theory, the intensity is proportional to the moment at the tip, so w = 2(1 − t), Y ∝ a2 , κ = 5
and Ha (sa) = s/2 − 2s2 /3 + s5 /6 ≥ 0. The ordering is therefore not tied to the square-root scaling of Y .
Corollary 2 (Reversing the stress gradient). Under the ordering Ha ≥ 0, every bounded nonincreasing σ
gives 0 ≤ ∆V /C ≤ (sup σ − inf σ) maxz Ha .

Anonymous preprint

/

17 December 2026

/

Not peer reviewed

4


If σ becomes more compressive with depth along the entire flaw, the ordering gives ∆V ≥ 0. If also W [σ] < 0,
pressure rises. Strict volume increase requires a stress decrease where the contrast is positive. A buried
compressive peak has been used to stabilize cracks in glass [14, 15]. Section 6.4 explores its effect on critical
volume. A weakening shield can leave a positive ∆V inherited from shorter lengths, as Eq. (6) shows.

4

Where the lithium sits

General identity. Write the applied pressure as P f (x) with f prescribed and K[f ] > 0, and let Mχ
integrate the gap only over an occupied region selected by χ(x). If the prestressed specimen has a different
threshold K∗ + δK, superposition gives
∆P =

Y S + δK
,
K[f ]

∆Vχ = Mχ [σ] + Mχ [f ]

Y S + δK
.
K[f ]

(10)

With P0 = K∗ /K[f ] and common toughness, ∆P/P0 = Y S/K∗ for every prescribed load shape. Changing
the patch can change the absolute pressure while leaving this fractional gain invariant. A reproducible
dependence of that ratio on the patch would contradict the fixed-load, open, linear comparison.
Pressure gradient. For full occupancy let t = x/a and fg = 1 + g(2t − 1), |g| ≤ 1, so that P is the mean
pressure and g < 0 biases the load to the mouth. With α = U [2t − 1], β = W [2t − 1] and d = U [σ] − W [σ],
S(β − α) g
d
∆V (g)
=d−
,
gc =
.
(11)
C
1 + βg
S(β − α) − dβ
Ra
Under the ordering, β − α = (2/a) 0 Ha dx ≥ 0, so for S > 0 the shift decreases as the pressure is biased
to the tip if the weights differ. A finite crossing requires a nonzero denominator, |gc | ≤ 1, 1 + βgc > 0 and
admissible open gaps.
Toughness.

Under uniform pressure, Eq. (10) becomes
∆p = S + δK/Y,

∆V = C (d + δK/Y ).

(12)

If d < 0 < S, a pressure gain with a volume loss requires −Y S < δK < −Y d.
Partly filled cracks. At common toughness take f and a nonnegative occupancy mask χ fixed in physical
coordinates, with W [f ] > 0, Cχ = Mχ [1] > 0 and Rintegrable normalized weights. Define Uχ = Mχ /Cχ ,
a
Hχ (z) = Uχ [Iz ] − W [Iz ], ρ = Uχ [f ]/W [f ] and Bχ = 0 Hχ dσ. Then
∆Vχ
= (ρ − 1) S − Bχ .
Cχ

(13)

The first term measures the effect of redistributing the load. The second captures the stress gradient.
Proposition 3 (Shielding with a prescribed load shape). For every bounded nondecreasing σ with S ≥ 0,
with constant offsets admitted, ∆Vχ ≤ 0 if and only if Hχ ≥ 0 everywhere and ρ ≤ 1.
Proof. Sufficiency is Eq. (13). Uniform compression gives ρ ≤ 1. For any z, a unit upward step with its
W -average subtracted has S = 0 and shift −Hχ (z).
To obtain the mixed compliance,
R a let gq denote the full gap under a fixed spatial load q. For one advancing
tip the length derivative of 12 0 qgq dx is Ka [q]2 /E ′ . Replace q by q + ηχ, differentiate in η at zero and use
reciprocity. Integration from zero length gives
Z a
Mχ [q] =
Ws [χ] Ws [q] dC(s).
0

Anonymous preprint

/

17 December 2026

/

Not peer reviewed

5


a (µm)

p0

pσ

∆p/p0

∆ϕeq (mV)

V0

Vσ

∆V /V0

∆Q (mC m−1 )

7.5
12
15
30
45

168.87
127.38
109.53
59.02
32.98

249.72
187.76
153.98
72.90
39.52

+47.9%
+47.4%
+40.6%
+23.5%
+19.8%

+10.9
+8.1
+6.0
+1.9
+0.9

0.2418
0.4918
0.6904
2.0495
4.1630

0.2369
0.4339
0.5532
1.5028
3.1381

−2.0%
−11.8%
−19.9%
−26.7%
−24.6%

−0.04
−0.43
−1.02
−4.06
−7.61

Table 1: Uniform-pressure thresholds. Pressures in MPa, areas in µm2 (volume per unit front). ∆ϕeq and ∆Q denote
changes in equilibrium shift magnitude and retained charge equivalent per metre of crack front. Percentages use
unrounded values.

Both spatial profiles are restricted to [0, s] at each virtual length. For nonnegative scale-invariant weights,
Uχ is a weighted average of Ws over s ≤ a, hence Hχ ≥ 0. A nondecreasing f has ρ ≤ 1. For a tip patch
f = χ = 1 − Ib , ρ − 1 = −Hχ (b)/W [1 − Ib ] ≤ 0. Both terms in Eq. (13) are then nonpositive for S ≥ 0 and
nondecreasing σ. For a mouth patch f = χ = Ib , ρ − 1 = Hχ (b)/W [Ib ] ≥ 0. If ρ > 1, the shift becomes
positive for S > Sc = Bχ /(ρ − 1). For ρ = 1 only the gradient term remains.
Fixed lithium pressure. A patch at fixed fill fraction lets the pressure float. The wedge picture of
propagation [5] suggests fixing the pressure p and varying the filled length. Lithium occupies [0, ℓ], and the
dry tip advances when the filament is long enough. The tip extends when p K[Iℓ ] + K[σ] = K∗ , that is
Wa [Iℓσ ] = pσ /p,

Wa [Iℓ0 ] = p0 /p.

(14)

For a nonnegative intensity density, choose the shortest filled interval reaching the required intensity. The
cumulative weight is continuous and nondecreasing. At a common positive pressure p ≥ max(p0 , pσ ) with
both thresholds positive and both cracks open, ℓσ > ℓ0 exactly when S > 0. The difference between the two
occupied areas has no fixed sign. The treated area is pMℓσ [Iℓσ ] + Mℓσ [σ], where Mℓ integrates the gap over
[0, ℓ].

5

Results for a finite strip

The strip is 100 µm thick with a single surface crack at midspan (Fig. 1a). We take E = 150 GPa, ν = 0.25
and K∗ = 0.95 MPa m1/2 as illustrative garnet-scale inputs. With z the depth from the nearer surface in µm,
the prestress in MPa is

σ(z) = −85 + 85 + 85 · 11
(15)
39 min{1, max[0, (z − 6)/10]},
averaged in 1 µm bins. Two compressive layers are balanced by a tensile core at +23.97 MPa. Force and
moment vanish. We prescribe this illustrative profile independently of the measurements on treated specimens.
The plane-strain problem is solved by finite elements with nodal release, and crack-face contact is enforced
where the linear solution would overlap (Methods). Numbers below are for the finest mesh unless stated.

5.1

Uniform pressure and full filling

Figure 3 and Table 1 give the two thresholds. The prestressed strip needs more pressure at every length from
1 to 49 µm, by up to 49.5% near 9 µm. Uniform compression leaves the occupied area unchanged for a flaw
wholly in the uniform zone. The computed change is below 0.01% up to 5.75 µm. At the 6 µm transition the
centered intensity estimate samples one segment ahead. Beyond this transition the area is smaller over the
remaining sweep, with a peak reduction of 27.3% at 23.5 µm. At 45 µm the pressure is 19.8% higher while
the opening area is 1.025 µm2 smaller.
On the sampled branch from 1 to 49 µm, Vσ (a) rises and pσ (a) falls, consistent with local stability under
ideal volume control and instability under pressure control. The equivalent equilibrium shift increases by
Anonymous preprint

/

17 December 2026

/

Not peer reviewed

6


Normal stress (MPa)

20

tension

0
−20
−40

compression

−60
−80
0

10

20

30

40

50

Higher pressure over 2–49 µm
400

prestressed

20
100

stress-free

20

2
10

prestressed

0

0
10

20

30

40

5

30
10

50

d

20

30

40

50

Pressure gain, lithium loss
Change at extension (%)

30

4

Charge equivalent (mC/m)

Lithium area at extension (µm²)

Less lithium beyond the layer

1

10

Crack length a (µm)

5

3

stress-free

50

Depth from surface (µm)

c

40

200

Equilibrium shift (mV)

b

Prestress on the crack path

Pressure at extension (MPa)

a

40

pressure
20

0

lithium area

−20

Crack length a (µm)

10

20

30

40

50

Crack length a (µm)

Figure 3: Thresholds along the crack path, uniform pressure and full filling. (a) Prestress of Eq. (15).
(b) Pressure at extension with the ideal equilibrium shift on the right axis. (c) Occupied area and retained charge
equivalent. (d) Relative changes from the reference. The plotted range is 2–49 µm at common toughness with 1600
divisions.

10.9 mV at 7.5 µm and by 0.9 mV at 45 µm. The 45 µm flaw retains the equivalent of 7.6 mC less lithium per
metre of front. These are changes in the critical state. The charge needed to reach that state depends on the
starting inventory and losses.

5.2

Does the ordering survive finite width?

The finite strip has no scale-invariant weight, so Corollary 1(ii) does not apply. We evaluated Ha at every
integer-micron cut for every mesh-aligned length. For 7.5 ≤ a ≤ 45 µm (601 lengths, 15,455 interior cuts)
the smallest contrast is 0.00785. For 45 ≤ a ≤ 90 µm, up to nine-tenths of the thickness, another 48,284
interior cuts have a smallest contrast of 0.00062. The two coarser meshes give 0.00067. The sampled check
of Corollary 1(i) was also consistent with the ordering. The intensity share of each integer-micron prefix
showed no increase above 10−10 in the 63,902 tested length steps up to 90 µm. Equation (8) was confirmed
to four or more digits at three test points. The smallest sampled contrast decreases for deep cracks. Proving
the monotonicity in Corollary 1(i) for all cuts and lengths would suffice for the continuum strip. A positive
contrast alone does not imply that S is positive.

Anonymous preprint

/

17 December 2026

/

Not peer reviewed

7


Lithium area change (%)

Mouth bias reverses short cracks

b

10
0
−10

7.5 µm
−20

12 µm
−30

45 µm
−0.6

−0.3

0.0

0.3

0.6

Occupied area change (%)

a

Mouth filling flips the sign below 16 µm
20
10
0

−20
10

Full

Mouth half

Mouth half
sum
load shape, (ρ−1)S
stress gradient, −B
−20

0

20

40

30

40

45 µm: stress gradient decides

Full

Tip half

20

Crack length a (µm)

d

7.5 µm: load shape decides

tip half filled

−10

Pressure slope g (negative: mouth-biased)

c

mouth half filled

Tip half

60

−10.0 −7.5 −5.0 −2.5

Area shift / compliance (MPa)

0.0

2.5

Area shift / compliance (MPa)

Figure 4: Where the lithium sits changes the answer for short cracks. (a) Fully filled crack with a linear
pressure profile, Eq. (11). Dots mark gc . (b) Only one half of the crack is pressurized and counted, every 0.5 µm, with
crack-face contact enforced (800 divisions). (c, d) The two terms of Eq. (13) and their sum (diamonds), in pressure
units, for the fully filled crack and the two half-filled cases.

5.3

Pressure gradients and partial filling

A pressure biased to the mouth reverses the sign for short flaws (Fig. 4a). At 7.5 µm, (α, β) = (−0.190, 0.201),
d = −3.46 MPa and S = 80.8 MPa give gc = −0.107, corresponding to a mouth pressure 10.7% above the
mean. At 12 µm the crossing is at gc = −0.592, and at 15, 30 and 45 µm the roots lie outside [−1, 1]. For the
45 µm flaw the reduction stays between 20.1% and 30.5% over −0.6 ≤ g ≤ 0.6.
Binary filling shows the same asymmetry (Table 2, Fig. 4b). Filling only the mouth half increases the occupied
area by 21.5% at 7.5 µm and the sign changes near 16 µm. Filling only the tip half reduces it at every length,
by 12% to 23%. All 30 prestressed patch cases need more pressure than their reference. In the 22 open cases
the fractional gain equals that of the fully filled crack, as Eq. (10) requires. In the eight with contact it is
smaller. The mouth-quarter patch at 7.5 µm reaches 1.32 GPa and is an extreme loading test. A tip-only
patch presupposes a local supply or trapped lithium, for which the calculation offers no mechanism.
Equation (13) explains the reversal (Fig. 4c,d). For the 7.5 µm mouth half, ρ = 1.90 and Bχ = 3.7 MPa,
so shielding above Sc = 4.1 MPa turns the shift positive, and the example provides S = 80.8 MPa. For the
45 µm mouth half, ρ = 1.30 and Bχ = 10.7 MPa, so Sc = 35.5 MPa exceeds the available 6.5 MPa and the
stress gradient wins. The tip halves have ρ = 0.83 and 0.87, with both terms reducing the volume. A fill
fraction alone therefore cannot specify the volume shift. Its position is needed.

Anonymous preprint

/

17 December 2026

/

Not peer reviewed

8


a (µm)
7.5
12
15
30
45

Mouth fraction filled

Tip fraction filled

25%

75%

25%

50%

75%

+15.1
+6.9
−2.1
−17.0
−19.5

c

−12.1
−18.8c
−21.9c
−15.0c
−13.5

−8.1
−17.3
−23.7
−22.5
−18.4

+27.6
+21.1
+11.5
−12.9
−21.7

50%
+21.5
+13.9
+4.3
−15.8
−20.4

−10.6
−11.7c
−11.8c
−4.9c
−5.8c

Table 2: Percent change of occupied lithium area for binary loading. Only part of the crack is pressurized and
counted, the rest is dry. Each reference has the same wetted region. c Crack-face contact was active in the prestressed
solution. In all eight cases the dry mouth closes.
Prestress needs a longer filament
45
40
35
30
25

prestressed

20
15
10

stress-free

50

100

b
Lithium area at extension (µm²)

Filled length at extension (µm)

a

150

Less area at zero initial gap
4.5
4.0
3.5

stress-free

3.0
2.5
2.0

prestressed

1.5

200

Lithium pressure (MPa)

50

100

150

200

Lithium pressure (MPa)

Figure 5: A 45 µm crack filled from the mouth at fixed lithium pressure, Eq. (14). (a) Filled length at
which the dry tip extends. (b) Lithium area in the filled part at that state. Contact was enforced and did not occur
(800 divisions).

5.4

Filled length at fixed pressure

With the lithium pressure held fixed and the filled length free (Fig. 5), the prestressed 45 µm flaw needs a
filament 20% to 25% longer over the whole range from 41 to 200 MPa. At 60 MPa the critical length rises
from 23.3 to 28.9 µm. It still holds less lithium at that state, by 9% at 60 MPa and by 8% to 27% over the
range. For a 30 µm flaw the filament is 14% to 26% longer between 75 and 300 MPa and the lithium change
runs from −34% to +2%. Tomography can resolve filled length [5]. Testing Eq. (14) would also require an
independent constraint on the pressure distribution.

6

Limits of the pressure and volume comparison

6.1

Storage in a pre-existing opening

Suppose a common initial aperture b0 (x) adds storage without changing the elastic response, pressure
distribution, occupied lengths or contact. If both specimens fill the same interval, the added area cancels in
∆V . When the two fill lengths differ at fixed pressure, the corrected area change and the equality condition
are
Z ℓσ
∆Vel
∆Vtot = ∆Vel +
b0 (x) dx,
b̄c = −
.
(16)
ℓ
σ − ℓ0
ℓ0
Anonymous preprint

/

17 December 2026

/

Not peer reviewed

9


a Storage at fixed pressure

b Shielding of deep flaws
0.7

4

Pressure gain, S (MPa)

Occupied area change (%)

6

60.35 nm

2
0
−2
−4
−6
−8

Nodal release
Interaction integral

0.6
0.5
0.4
0.3
0.2
0.1
0.0
−0.1

−10
0

30

60

90

120

78

Initial aperture (nm)

81

84

87

90

Crack length (µm)

Figure 6: Two limits on the threshold comparison. (a) Relative change in occupied area for a 45 µm flaw
at 60 MPa with an assumed common, constant initial aperture over both filled intervals. The additional storage is
evaluated after the elastic solve (n = 800). (b) Pressure gain at large depth for uniform pressure, full filling and zero
initial aperture. The two solvers disagree on the sign at 84 µm but agree at 87 and 90 µm.

Here ∆Vel is the zero-aperture difference and b̄c is the mean aperture over the extra interval that gives equal
total areas, for ℓσ > ℓ0 and ∆Vel < 0. The crossover therefore depends on the opening specifically between
the two fronts. A fractional change additionally depends on the initial area behind both fronts.
For the 45 µm crack at 60 MPa, the 800-division calculation gives ℓ0 = 23.270 µm, ℓσ = 28.918 µm, V0 = 3.6560
and Vσ = 3.3152 µm2 . A mean gap of 60.35 nm over the extra 5.648 µm cancels the deficit. A common 100 nm
gap throughout both filled regions changes the relative shift from −9.32% to +3.74% (Fig. 6a). The gap
can taper to zero ahead of both filled intervals. In a real flaw an aperture can also affect pressure, flow and
contact. Equation (16) isolates the storage effect and makes no prediction of those changes.

6.2

Pressure shielding near the opposite surface

In the mirrored profile, the residual stress starts to decrease again at a depth of 84 µm. The monotone-profile
hypothesis then fails along the complete flaw. Even where the ordering of the weights holds, shielding depends
on the sign of −W [σ]. We extended the full-filling calculation to 90 µm, using the same unscaled profile and
verifying positive sampled gaps away from the tip. Both methods give a positive S at 80 µm and negative
values at 87 and 90 µm (Fig. 6b and Table 8). At 84 µm the release and interaction methods give +0.00024
and −0.00295 MPa, respectively. These small values do not resolve the exact crossover.
At 90 µm the interaction calculation gives a pressure decrease from 1.632 to 1.548 MPa (−5.13%) and an
occupied area decrease of 25.15%. The release calculation gives S = −0.082 MPa and a 25.04% area reduction.
This loss of shielding occurs with the faces open. Increasing the amplitude until the mouth closes, considered
next, is a different way to lose protection.

6.3

Crack closure and core tension

The linear comparison assumes open faces. Under uniform pressure the net traction on the mouth of the
45 µm flaw is already compressive in the example (−45.5 MPa), and the mouth stays open only because
the rest of the crack props it. To find where this fails we multiplied the profile by a factor and solved the
frictionless contact problem (Fig. 7a–c). We impose pressure on the open region and allow compressive
reactions at closed nodes. A closed segment contains no volume in this model. The calculation assumes the
open pocket can sustain pressure even if the mouth closes.
Anonymous preprint

/

17 December 2026

/

Not peer reviewed

10


Three regimes of the scaled profile

b

2k

prestress alone
1k
500

mouth closed
200

open crack

100
example profile
10

20

30

40

Pressure / stress-free value

Surface compression (MPa)

a

Closure caps the pressure gain
15 µm
3
open-crack
formula

2

30 µm

1

45 µm
0
0

d

Less lithium is held
1.0
0.8

45 µm

0.6
0.4

30 µm

0.2

15 µm

0.0
0

200

400

600

800

200

400

600

800

1000

Surface compression (MPa)

1000

Pressure / stress-free value

c

Lithium area / stress-free value

Crack length a (µm)

A 2 µm layer stays open to ~0.8 GPa
2 µm

2.2
2.0
1.8

4 µm

1.6
1.4

10 µm

1.2

20 µm
45 µm

1.0

Surface compression (MPa)

0

250

500

750

1000

Layer amplitude (MPa)

Figure 7: Beyond the open crack. (a) The profile of Eq. (15) multiplied by a factor, so that the core tension
scales with the surface compression. Below the solid line the crack is open at threshold and Sections 2–5 apply. Above
it the mouth closes. Above the dashed line the prestress alone reaches the extension criterion. The grey bar marks 300
MPa to 1 GPa, the range reported for ion-exchanged LLZTO [3]. The dotted line is the example. (b, c) Pressure and
lithium area at extension, relative to the stress-free strip, with closure enforced (solid) and from Eqs. (1)–(2) (dotted,
shown just past closure). Crosses mark the first sampled prestress with zero required pressure. An open pocket there
is geometric space, with no implied lithium content. (d) Pressure ratio for a thin diffusion-type layer of depth 2 µm at
five crack lengths. The abscissa is the amplitude σs of Eq. (17). Uniform pressure, full filling, 800 divisions.

Three regimes appear. Open. Below a closure line the formulas of Section 2 are exact. The line lies at
330 MPa of surface compression for a 15 µm flaw and falls to a minimum of 187 MPa at 37.5 µm. Flaws inside
the uniform layer never close. Mouth closed. Above the line a mechanically closed mouth can isolate the
remaining pocket. The open-crack formula then fails qualitatively. For the 45 µm flaw the pressure threshold
peaks at 1.44 times the stress-free value at closure and then falls with further compression, to 0.76 at 306 MPa
where the formula predicts 1.71. For the 30 µm flaw the peak is 1.52. Prestress alone. At 406 MPa (45 µm)
and 612 MPa (30 µm) the prestress alone reaches the onset criterion. Sustained propagation would require a
separate analysis of the evolving crack. The core tension that balances the surface layers is 28% of the surface
compression. The 15 µm flaw, which ends in the graded region, reaches 3.2 times the stress-free pressure at
1.02 GPa, against 5.9 from the open-crack formula, with 7% of the stress-free lithium area.
√
For the scaled profile, a dimensionless layer strength Λ = σs πd/K∗ is 0.53 in the example and 1.16 at the
lowest closure point. Here σs is the magnitude of surface compression and d = 11 µm is the equivalent layer
depth from the force balance. Further compression can remove pressure protection for long flaws. A closed
mouth may impede supply to a pocket, which would require a transport calculation.

Anonymous preprint

/

17 December 2026

/

Not peer reviewed

11


Per 100 MPa (open crack)

At σs = 1 GPa, closure enforced

a (µm)

∆p/p0

∆V /V0

pσ /p0

Vσ /V0

closed (µm)

2
4
10
20
45

+12.2%
+8.1%
+4.6%
+3.1%
+2.4%

−4.7%
−6.4%
−5.0%
−3.7%
−2.7%

2.22
1.76
1.39
1.27
1.24

0.53
0.41
0.56
0.65
0.73

0
0.25
0.38
0.25
0

Table 3: Threshold changes for the thin layer in Eq. (17) under uniform pressure and full filling, n = 800. The last
column estimates closed length as the number of nodes with positive reaction times the spacing. The surface stress is
−0.977 σs .

a

Equal compressive
dose

b

c

Short flaws lose
pressure margin

Short flaws can gain
lithium margin
10

Pressure change (%)

Normal stress (MPa)

0
−20
buried
peak

−40
−60

surface
layer

−80

Lithium area change (%)

50

20

40
30
20
10

−100

5
0
−5
−10
−15
−20
−25

0
0

20

0

Depth from surface (µm)

20

40

0

Crack length a (µm)

20

40

Crack length a (µm)

Figure 8: Design rule of Corollary 2. (a) The surface layer of Eq. (15) and a profile with the same integrated
compression (841.5 MPa µm per face) whose peak lies 8 µm below the surface. Both curves precede bin averaging.
(b, c) Change of the pressure and lithium-area thresholds under uniform pressure and full filling. Both curves use
open-crack superposition (n = 800). Sampled free-node gaps were positive for the buried profile.

A thin diffusion-type layer.
the calculation for

Layer depth relative to thickness decides which regime applies. We repeated


σ(z) = −σs erfc(z/d) − τ ,

d = 2 µm,

(17)

applied on both faces, where τ = 0.023 balances the force so that the core tension is 2.3% of the amplitude
σs (Fig. 7d, Table 3). All five lengths stay open to approximately 0.8 GPa. The largest estimated closed
length at 1 GPa occurs for the 10 µm flaw. It changes from 0.50 to 0.375 to 0.3125 µm as n increases from
400 to 800 to 1600. The onset estimate is less sensitive to the mesh (Table 5). Using the erfc scale d gives
Λ = 2.6 at 1 GPa. Closure also depends on flaw length relative to the layer depth and on the core tension.
The volume result is unchanged in kind. A 4 µm flaw gains 8% in pressure and loses 6% in lithium area per
100 MPa. At 1 GPa it needs 1.76 times the pressure and holds 0.41 times the lithium.

6.4

Burying the compressive peak

Corollary 2 motivates moving the compressive peak below the surface. Figure 8 compares the surface
treatment with a second profile starting at −20 MPa at the surface, falling linearly to a peak of −105 MPa at
8 µm, then rising to a core tension of +24.2 MPa at 16 µm. Its compressive dose and outer extent match the
surface layer, and its core tension is within 1 MPa of it. At 8 µm the change in occupied area shifts from
−2.60% for the surface layer to +9.76% for the buried peak, while the pressure gain falls from 48.87% to
Anonymous preprint

/

17 December 2026

/

Not peer reviewed

12


a (µm)
Equal pressure, −Y S
Equal volume, −Y d

7.5

12

15

30

45

−0.455
+0.019

−0.450
+0.112

−0.386
+0.189

−0.223
+0.253

−0.188
+0.234

Table 4: Change of the prestressed specimen’s toughness, in MPa m1/2 , at which the pressure or the lithium area
equals that of the reference under uniform pressure, from Eq. (12).

a

Higher mean, lower tip pressure

b

The mouth is squeezed

stress-free

Full opening (nm)

Lithium pressure (MPa)

100
80

60

prestressed
40

stress-free

20

80

60

40

prestressed
20

0

0
0

10

20

30

40

0

Depth from mouth (µm)

10

20

30

40

Depth from mouth (µm)

Figure 9: Steady extrusion in a 45 µm fully filled crack, exponent m = 6.6 and zero outlet pressure. Each
specimen has its own source strength, set by the fracture threshold. 1600 divisions.

43.29%. At 4 µm the pressure gain falls from 36% to 19%. The buried peak therefore trades pressure shielding
of short flaws for increased storage at some lengths.
The area advantage persists even as shielding starts to weaken. Between 9 and 12 µm the buried profile’s S
falls from 73.03 to 63.64 MPa while the area shift declines from +9.65% to +0.47%. It is −1.10% at 12.25 µm.
Equation (6) relates the derivative of the absolute shift to the derivative of shielding. The sign of the shift
itself depends on the comparison with all shorter virtual lengths.

6.5

Toughness that differs or changes under bias

A change of effective toughness can swamp a small opening difference (Table 4). For the 7.5 µm flaw a
toughness increase of 0.019 MPa m1/2 , 2% of K∗ , cancels the volume shift. That is small compared with the
spread of published toughness values, and electrochemical degradation may change the effective threshold
under bias [7]. A paired measurement is needed to establish the short-flaw sign. For the 45 µm flaw the
predicted reduction ranges from 21.3% to 29.2% when the common toughness is varied over eight group
means between 0.80 and 1.10 MPa m1/2 taken from pillar-splitting and indentation data [20].

6.6

Lithium that flows

A prescribed pressure shape leaves its origin open. As a sensitivity test we solved a narrow-slot model in
which incompressible lithium is plated at speed v on each wall, escapes only at the mouth and obeys a no-slip
power law |γ̇| = D|τ |m . With b(x) the elastic half-gap,
2v(a − x) =

Anonymous preprint

/

2Db2
(b p′ )m ,
m+2

p′ = λ (a − x)1/m b−1−2/m ,

17 December 2026

/

Not peer reviewed

λ=

h (m + 2) v i1/m
D

.

(18)

13


At 45 µm the mean pressure rises from 33.2 to 40.2 MPa while the tip pressure falls from 91.7 to 84.1 MPa, and
the lithium area falls from 3.115 to 2.270 µm2 (−27.1%, Fig. 9). At 7.5 µm the change is −17.9%, much larger
than under uniform pressure because the flow biases the load to the tip. The area is smaller at all five lengths
for m = 3, 5.9, 6.6, 7.3, 10 at zero outlet pressure and for m = 6.6 at 10 MPa, by 16% to 33%. Each specimen
has its own steady source strength. A common prescribed current would need another calculation. The wall
strain rates implied by the bulk-lithium creep fit of Ref. [21] fall inside its calibrated window (2 × 10−5 to
2 × 10−3 s−1 ) only for the 7.5 µm flaw and are of order 10−11 to 10−10 s−1 at 45 µm, so the flow law is an
extrapolation there, and confinement and interfacial slip are untested.

7

Implications for experiment

The strongest tests pair pressure measurements with independently resolved opening profiles.
1. Inert pressurization. Use matched flaws with measured initial apertures, residual stress profiles and
fracture resistances. Verify pressure uniformity and the instant of first extension. Integrate the gap
per unit front. The predicted area differences for the surface layer are 1.025 µm2 at 45 µm and only
0.005 µm2 at 7.5 µm.
2. Opening share. Measure normalized opening profiles under uniform pressure at nearby lengths. Compare
the area up to a common physical cut. A resolved positive derivative would contradict the ordering
there.
3. Fixed-pressure filling. Use tomography to measure the advancing lithium front and initial aperture.
For the 45 µm example the required filament is 20–25% longer over 41–200 MPa at matched pressure.
Matching applied overpotential alone does not enforce this condition. The extra interval in Eq. (16) is
particularly important.
4. Charge inventory. Track lithium entering the flaw, escaping lithium and the starting inventory. For
the zero-aperture, fully filled example at 45 µm, the retained charge equivalent is smaller at a higher
pressure. A low charging rate by itself does not establish negligible escape.
5. Load-shape invariance. For the three open cases with full and half-patch loading, the fractional pressure
gain is 47.9% at 7.5 µm and 19.8% at 45 µm. A reproducible dependence on the patch would challenge
the assumed linear comparison. Contact, evolving resistance or a different pressure distribution between
specimens could account for it.
Limitations. The calculation concerns one straight flaw in plane strain. It omits grain-scale anisotropy,
branching, competing defects, mixed-mode loading, three-dimensional curvature, evolving chemistry and
current partition. Electrochemical corrosion [7], mechanical penetration [6], interior initiation and deflection [8]
make those limitations experimentally relevant. Recent coupled calculations also give driving forces that differ
from purely mechanical measures [11]. The examples are hypothetical stress profiles, not reconstructions of
the ion-exchanged specimens in Ref. [3]. The cited experiments do not establish the paired critical volumes.

8

Conclusions

An opening profile under uniform pressure gives a test for the sign of the critical volume change under
monotone prestress. In the open linear model, the area fraction between the mouth and a fixed cut must be
nonincreasing with length for every such cut. We establish this ordering for a class of scale-invariant weights.
Calculations on a finite strip support it at the sampled cuts and lengths.
For the surface treatment, pressure increases through the 1–49 µm sweep while the fully occupied volume
decreases beyond the uniform zone. Burying the peak can increase both thresholds relative to a stress-free
specimen at selected lengths. The sign also depends on where lithium acts and on how much pre-existing

Anonymous preprint

/

17 December 2026

/

Not peer reviewed

14


space it occupies. At 60 MPa in the 45 µm example, a mean initial aperture of about 60 nm over the extra
filled interval cancels the area reduction in a storage-only comparison.
Near the opposite surface, shielding can reverse even with open faces. At higher stress amplitudes a closed
mouth and balancing core tension can also remove pressure protection. Interpreting any of these effects in a
cell requires pressure, occupancy and resistance measurements. A critical volume alone cannot determine
time to failure or critical current density.

Methods
Elastic solver. The strip is 100 µm thick and 800 µm long with the crack plane at midspan. By symmetry
one 400 µm half is meshed with bilinear quadrilaterals and 2 × 2 Gauss integration, with n = 400, 800 or
1600 uniform divisions through the thickness (h = 100/n µm). Away from the crack plane five rows have
height h. Subsequent heights grow by a factor 1.15 and the last is trimmed. Normal displacement is fixed
on the uncut ligament, one tangential datum removes translation and the outer boundaries are free. The
traction released on cutting is prescribed. End relaxation of the prestress is neglected.
Condensing all other degrees of freedom gives a normal stiffness A for the crack-plane nodes. For a crack
with i = a/h released nodes, Ai = Li LT
i is the leading block and consistent nodal forces f represent segment
tractions. The half-opening is u = A−1
i f and the gap integral follows by the trapezoid rule. Because the
Cholesky factors are
nested,
releasing
node
j changes the energy by the square of the jth entry of L−1 f . The
p
′
signed entry times E /h is a half-step stress intensity, linear in the load. Intensities at a nodal crack length
are the mean of the two adjacent half-steps. A load defined in space is held fixed in that stencil. A tip load
continues through the next segment and a mouth-patch end stays at its coordinate. For uniform pressure,
releasing node j adds 2(L−1 f1 )2j to the compliance and has shielding −(L−1 fσ )j /(L−1 f1 )j , the discrete form
of Eq. (5).
Fixed-pressure patches. For each pressure, bisection on the number of filled segments locates the first
crossing of the critical intensity for a mouth patch. Linear interpolation between the adjacent nodes gives
both the filled length and the occupied area. The additional aperture term is applied only after this solve.
The patch endpoint remains at a fixed coordinate in the release stencil.
Contact. Where the linear solution overlaps, an active-set method imposes u ≥ 0, r = Ai u − f ≥ 0, uT r = 0.
We add the contact reactions to the nodal forces to estimate the tip intensity and bracket the pressure root
of K = K∗ . Contact is frictionless and normal. By symmetry no shear acts on the crack plane.
Extrusion. Starting from uniform pressure, the gradient of Eq. (18) is integrated by midpoint quadrature
from the outlet pressure at the mouth and scaled to attain K∗ . The gap is recomputed after blending 35% of
the new pressure into the previous iterate, until the largest pressure update divided by the tip pressure is
below 10−10 (about 50 iterations). Normal pressure only is passed to the ceramic. Wall shear traction is
neglected. Tip pressures are more mesh sensitive than areas. The reference tip pressure at 45 µm is 92.9, 92.2
and 91.7 MPa on the three
√ meshes, while the relative area change agrees to two decimal places (Table 6). Wall
strain rates use ϵ̇eq = ( 3 b|p′ |/(0.30 MPa))6.6 exp[−37 000/(RT )] s−1 at 298.15 K, with R in J mol−1 K−1 ,
from the constants of Ref. [21].
Verification. Table 6 gives the mesh dependence of three sensitive quantities. For uniform loading
the√intensity factor Y deviates from the handbook polynomial for an edge-cracked strip in tension [22],
Y / πa = 1.12 − 0.231ξ + 10.55ξ 2 − 21.72ξ 3 + 30.39ξ 4 with ξ = a/(100 µm), by less than 0.47% at ten lengths
between 2 and 45 µm. This tests the intensity normalization.
Stationary-tip check. A separately assembled solver uses tensor-product elements of degrees 3, 4 and 5
with Gauss–Lobatto interpolation and geometric refinement at the tip. A mode-I auxiliary solution with unit
Anonymous preprint

/

17 December 2026

/

Not peer reviewed

15


intensity yields the interaction integral [23]. For an upper half-square with outer path ΓR , normal n, face
traction q, displacement u and auxiliary superscript A, we evaluate
Z
Z a
 A

K
A
A
=
(σ : ϵ)nx − (σn) · u,x − (σ n) · u,x dl −
q(x)uA
y,x dx.
E′
ΓR
a−R
Here x runs along the crack, y across the opening and σ denotes the elastic stress tensor in this integral.
The face term is integrated analytically. Each result averages R/ min(a, 100 µm − a) = 0.177, 0.313, 0.427.
The mesh resolves both surface tapers where intersected. Table 7 compares degree 5 against the release
calculation. For the six full and half-patch cases through 45 µm the relative volume shifts agree within 0.04
percentage points. The high-order solver checks open states only.
n

b̄c (nm)

a = 37.5

a = 45

a = 45, p = 0

Thin, a = 10

400
800
1600

60.32
60.35
60.36

186.94
186.94
186.94

189.06
189.08
189.08

406.48
406.23
406.11

799.56
795.48
794.33

Table 5: Aperture crossover for the 45 µm flaw at 60 MPa and critical stress amplitudes in MPa. The next two
columns give first closure under the scaled surface profile at the indicated lengths in µm. The p = 0 column gives the
prestress-only extension threshold. The last column gives first closure for the thin layer.

n

h (µm)

Smallest interior H, 7.5 ≤ a ≤ 45 µm

gc at 7.5 µm

Flow ∆V /V0 at 45 µm

400
800
1600

0.2500
0.1250
0.0625

0.007862
0.007851
0.007845

−0.10394
−0.10614
−0.10698

−27.14%
−27.14%
−27.14%

Table 6: Mesh study.

a (µm)
7.5
7.5
7.5
45
45
45

Treated pressure (MPa)

Occupied change (%)

Filling

Release

Interaction

Release

Interaction

Full
Mouth half
Tip half
Full
Mouth half
Tip half

249.72
655.77
403.29
39.52
73.94
84.89

249.37
656.07
402.27
39.48
73.87
84.79

−2.049
+21.515
−12.098
−24.618
−20.383
−13.455

−2.068
+21.552
−12.112
−24.635
−20.402
−13.467

Table 7: Recomputed pressure thresholds and relative occupied area changes for the release (n = 1600) and interaction
(degree 5) solvers. The specimens have the same fill mask within each pair.

Anonymous preprint

/

17 December 2026

/

Not peer reviewed

16


S (MPa)

∆V /V0 (%)

a (µm)

Release

Interaction

Release

Interaction

80
84
87
90

+0.4105
+0.0002
−0.1025
−0.0817

+0.4092
−0.0030
−0.1057
−0.0837

−30.26
−33.72
−31.53
−25.04

−30.30
−33.81
−31.66
−25.15

Table 8: Deep cracks at full filling with the unscaled surface profile. Positive S denotes a pressure increase. The two
methods give opposite signs near zero at 84 µm. The extra digits facilitate comparison of the two calculations.

Data and code availability
Both elasticity implementations, a stand-alone notebook, numerical results and figure-generation code are
held in a separate computational supplement. This PDF contains the methods and reported results. The
results are simulations. The two formulations provide an internal numerical check.

Generative AI and research provenance
OpenAI ChatGPT developed the initial mathematical arguments, calculations and drafts for the first two
versions. The supplied third version credits Anthropic Claude with a new implementation of the release
calculation, analysis of opening shares, partial filling at fixed pressure, stress profiles and closure, and
changes to text and graphics. ChatGPT extended the initial-aperture and deep-flaw analyses, reran both
methods and prepared the current text, figures and bibliography. These tools contributed to research design
and interpretation as well as writing and programming. Some citations were assessed from abstracts or
bibliographic records. The source list is not an exhaustive review of priority.
The two solvers share physical assumptions. Their agreement does not establish the behavior of an
operating cell. No experimental validation or independent external reproduction is claimed.

References
[1] Y. Qi, C. Ban, and S. J. Harris. A new general paradigm for understanding and preventing Li metal penetration
through solid electrolytes. Joule, 4(12):2599–2608, 2020. 10.1016/j.joule.2020.10.009.
[2] C. D. Fincher, C. E. Athanasiou, C. Gilgenbach, M. Wang, B. W. Sheldon, W. C. Carter, and Y.-M. Chiang.
Controlling dendrite propagation in solid-state batteries with engineered stress. Joule, 6(12):2794–2809, 2022.
10.1016/j.joule.2022.10.011.
[3] S. Morris, C. Gan, H. D. Jagad, M. Fang, U. P. P. Gatesi, S. J. Harris, C. Shi, Y. Qi, and B. W. Sheldon. Critical
length scales to inhibit dendritic fracture in ion-exchanged LLZTO. Advanced Energy Materials, 16(33):e71296,
2026. 10.1002/aenm.71296.
[4] D. Mukherjee, S. Hao, P. R. Shearing, R. M. McMeeking, N. A. Fleck, and V. S. Deshpande. Ingress of Li into solid
electrolytes: cracking and sparsely filled cracks. Small Structures, 4(9):2300022, 2023. 10.1002/sstr.202300022.
[5] Z. Ning, G. Li, D. L. R. Melvin, Y. Chen, J. Bu, D. Spencer-Jolly, J. Liu, B. Hu, X. Gao, J. Perera, C. Gong, S. D.
Pu, S. Zhang, B. Liu, G. O. Hartley, A. J. Bodey, R. I. Todd, P. S. Grant, D. E. J. Armstrong, T. J. Marrow,
C. W. Monroe, and P. G. Bruce. Dendrite initiation and propagation in lithium metal solid-state batteries.
Nature, 618(7964):287–293, 2023. 10.1038/s41586-023-05970-4.
[6] Y. Zhang, S. Motahari, E. V. Woods, S. Zaefferer, P. Schweizer, Z. Zhang, Y. Liu, B. Gault, F. Roters, D. Raabe,
C. Scheu, Y. Joshi, S. Zhang, C. Liu, and G. Dehm. Mechanically driven Li dendrite penetration in garnet solid
electrolyte. Nature, 652(8111):912–918, 2026. 10.1038/s41586-026-10415-9.
Anonymous preprint

/

17 December 2026

/

Not peer reviewed

17


[7] C. D. Fincher, C. Gilgenbach, C. Roach, R. Osmundsen, A. Penn, M. D. Thouless, W. C. Carter, B. W. Sheldon,
J. M. LeBeau, and Y.-M. Chiang. Electrochemical corrosion accompanies dendrite growth in solid electrolytes.
Nature, 652(8111):906–911, 2026. 10.1038/s41586-026-10279-z.
[8] T. Cui, S. Wang, S. S. Lee, E. Barks, J. Cattermull, C. Melamed, Z. Jiang, M. Morrison, L. Narun, Y.-K. Tzeng,
N. Fujii, S. H. Kim, X. Xu, G. McConohy, P. M. Wallace, A. C. Lee, X. Cui, J.-H. Lee, W. C. Chueh, and X. W.
Gu. Dendrite initiation and deflection in biaxially stressed solid electrolytes. Nature, 655(8123):631–637, 2026.
10.1038/s41586-026-10734-x.
[9] H. Haftbaradaran, S. Esmizadeh, and A. Salvadori. Competing effects of current density and viscoplastic
deformation on the critical conditions for dendrite growth into solid-state lithium battery electrolytes. International
Journal of Solids and Structures, 254–255:111852, 2022. 10.1016/j.ijsolstr.2022.111852.
[10] M. Klinsmann, F. E. Hildebrand, M. Ganser, and R. M. McMeeking. Dendritic cracking in solid electrolytes
driven by lithium insertion. Journal of Power Sources, 442:227226, 2019. 10.1016/j.jpowsour.2019.227226.
[11] S. Shang, Y. Lu, H. Zhou, H. Bi, and L. Li. An extended energy-based method for dendritic cracking in solid-state
batteries. Acta Materialia, 312:122215, 2026. 10.1016/j.actamat.2026.122215.
[12] T. Dahm, S. Hainzl, and T. Fischer. Bidirectional and unidirectional fracture growth during hydrofracturing:
role of driving stress gradients. Journal of Geophysical Research: Solid Earth, 115(B12):B12322, 2010. 10.1029/
2009JB006817.
[13] A. Möri, C. Peruzzo, D. Garagash, and B. Lecampion. How stress barriers and fracture toughness heterogeneities
arrest buoyant hydraulic fractures. Rock Mechanics and Rock Engineering, 59(5):5561–5587, 2026. 10.1007/
s00603-024-03936-0.
[14] D. J. Green, R. Tandon, and V. M. Sglavo. Crack arrest and multiple cracking in glass through the use of
designed residual stress profiles. Science, 283(5406):1295–1297, 1999. 10.1126/science.283.5406.1295.
[15] R. Tandon and D. J. Green. Crack stability and T -curves due to macroscopic residual compressive stress profiles.
Journal of the American Ceramic Society, 74(8):1981–1986, 1991. 10.1111/j.1151-2916.1991.tb07818.x.
[16] J. R. Rice. Some remarks on elastic crack-tip stress fields. International Journal of Solids and Structures, 8(6):
751–758, 1972. 10.1016/0020-7683(72)90040-6.
[17] E. A. Carmona, M. J. Wang, Y. Song, J. Sakamoto, and P. Albertus. The effect of mechanical state on the
equilibrium potential of alkali metal/ceramic single-ion conductor systems. Advanced Energy Materials, 11(29):
2101355, 2021. 10.1002/aenm.202101355.
[18] M. Shaked and J. G. Shanthikumar. Stochastic Orders. Springer, first edition, 2007. ISBN 9780387329154.
10.1007/978-0-387-34675-5.
[19] I. N. Sneddon. The distribution of stress in the neighbourhood of a crack in an elastic solid. Proceedings of the
Royal Society of London. Series A, Mathematical and Physical Sciences, 187(1009):229–260, 1946. 10.1098/rspa.
1946.0077.
[20] J. F. Nonemacher, Y. Arinicheva, G. Yan, M. Finsterbusch, M. Krüger, and J. Malzbender. Fracture toughness
of single grains and polycrystalline Li7 La3 Zr2 O12 electrolyte material based on a pillar splitting method. Journal
of the European Ceramic Society, 40(8):3057–3064, 2020. 10.1016/j.jeurceramsoc.2020.03.028.
[21] W. S. LePage, Y. Chen, E. Kazyak, K.-H. Chen, A. J. Sanchez, A. Poli, E. M. Arruda, M. D. Thouless, and N. P.
Dasgupta. Lithium mechanics: roles of strain rate and temperature and implications for lithium metal batteries.
Journal of The Electrochemical Society, 166(2):A89–A97, 2019. 10.1149/2.0221902jes.
[22] H. Tada, P. C. Paris, and G. R. Irwin. The Stress Analysis of Cracks Handbook. ASME Press, third edition, 2000.
ISBN 9780791801536. 10.1115/1.801535.
[23] M. M. Chiaramonte, Y. Shen, L. M. Keer, and A. J. Lew. Computing stress intensity factors for curvilinear
cracks. International Journal for Numerical Methods in Engineering, 104(4):260–296, 2015. 10.1002/nme.4938.

Anonymous preprint

/

17 December 2026

/

Not peer reviewed

18

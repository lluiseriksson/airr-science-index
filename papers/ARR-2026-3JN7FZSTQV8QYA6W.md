# Effect of Winding Geometry on Far-Field Self-Shielding in a Stella Octangula Coil Array: Compact Circular Solenoids vs. Pyramidal Windings

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-3JN7FZSTQV8QYA6W/](https://airr.science/papers/ARR-2026-3JN7FZSTQV8QYA6W/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-3JN7FZSTQV8QYA6W/ARR-2026-3JN7FZSTQV8QYA6W-v4.pdf](https://airr.science/papers/ARR-2026-3JN7FZSTQV8QYA6W/ARR-2026-3JN7FZSTQV8QYA6W-v4.pdf)
- **AIRR Identifier:** `ARR-2026-3JN7FZSTQV8QYA6W` (`v4`) · **Date:** `2026-12-18` · **License:** `CC-BY-4.0`
- **Authors:** José Luis Costumero Burgos
- **Subjects:** Electromagnetism
- **Keywords:** Stella Octangula coil array, far-field self-shielding, quadrupole centering, hexadecapolar decay, winding geometry ablation, computational electromagnetics
- **AIRR-RATING-1.4 Screening:** 5.30/10 (5★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20263jn7fzstqv8qya6w.v4](https://n2t.net/ark:/77985/a1arr20263jn7fzstqv8qya6w.v4)

## How to Cite

> José Luis Costumero Burgos (2026). Effect of Winding Geometry on Far-Field Self-Shielding in a Stella Octangula Coil Array: Compact Circular Solenoids vs. Pyramidal Windings. AIRR.SCIENCE, ARR-2026-3JN7FZSTQV8QYA6W (v4). https://airr.science/papers/ARR-2026-3JN7FZSTQV8QYA6W/

```bibtex
@article{arr_2026_3jn7fzstqv8qya6w,
  author  = {José Luis Costumero Burgos},
  title   = {{Effect of Winding Geometry on Far-Field Self-Shielding in a Stella Octangula Coil Array: Compact Circular Solenoids vs. Pyramidal Windings}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-3JN7FZSTQV8QYA6W (v4)},
  url     = {https://airr.science/papers/ARR-2026-3JN7FZSTQV8QYA6W/},
}
```

## Abstract

The parent study TC-2026-01 established that a Stella Octangula coil array (eight tetrahedral pyramids on an octahedron, Config. A coaxial vertical) suppresses the far field by ~40 dB at 5R relative to an anti-Helmholtz reference while keeping an open working cavity [1]. This paper performs a coil shape ablation: the same eight-coil array is rebuilt with five distinct conductor geometries — pyramid (V0), pyramid with radial hedgehog mode (V0-B), conical pyramid (V1), circular solenoid (V2) and circular solenoid with radial hedgehog mode (V2-B) — plus two public baselines (triaxial 3-coil Helmholtz XYZ and anti-Helmholtz AH-6), all at equal dissipated power I^2 R at 100 kHz. The circular solenoid variants achieve the highest far-field attenuation (41.99 dB for V2-A and 43.44 dB for V2-B at 5R) with the largest wire clearance (19.5 mm and 18.99 mm), at the cost of a smaller cavity field (62.16 uT/sqrt(W) vs 72.55 for V0-A) and a higher peak gradient than the pyramid. A Monte Carlo study (N = 1000 per variant, +/-2% L/C detuning, phase jitter 0.1-5 deg) shows that current control is robust (worst case 39.69 dB for V2-B) while open-voltage excitation collapses the attenuation to 5.6-11.37 dB across variants, confirming that independently driven channels require active current control. The ablation isolates the geometric degrees of freedom that matter: circular winding beats pyramid for attenuation and clearance, and the compact solenoid V2-A is quadrupole-centred by the analytic law z_polar + 3 z_eq = 0 (Q_zz = 0, pure hexadecapolar r^-6.00 decay), so it outperforms the parent pyramid at both 5R and 10R; the radial hedgehog mode adds 1.45-2.22 dB of attenuation but worsens the useful-to-leakage figure of merit B_cav/B_5R by -5.39 dB (V2-B vs V2-A) and -10.01 dB (V0-B vs V0-A), so it is a central-null niche (B = 0), not a global improvement; pitch sensitivity is moderate for the centred axial solenoid (2.70 dB from 2.15 to 3.50 mm) and larger for the radial hedgehog mode (7.91 dB). Companion repository: https://github.com/jlcostumero/Tetra-Coil-Shape-Ablation (Release v1.3.0, Zenodo Concept DOI 10.5281/zenodo.25338225); follow-up to ARR-2026-4R82ZJE6HS99GR3K.

## Full Text

Preprint Working Paper · Applied Electromagnetics & Multi-Coil Architectures TC-2026-02 · December 17, 2026
WORKING PAPER SERIES · COMPUTATIONAL ELECTROMAGNETICS & COIL ARCHITECTURES ·
TC-2026-02
Date: December 17, 2026 · Preprint v4.0 (AIRR.SCIENCE Revision 4) · License: CC-BY-4.0
Eﬀect of Winding Geometry on Far-Field Self-Shielding in
a Stella Octangula Coil Array:
Compact Circular Solenoids vs. Pyramidal Windings
José Luis Costumero Burgos1
Independent Applied Electromagnetics Research · Madrid, Spain
December 17, 2026
Abstract. The parent study TC-2026-01 established that a Stella Octangula coil array (eight tetrahedral pyramids
on an octahedron, Conﬁg. A coaxial vertical) suppresses the far ﬁeld by ∼40 dB at 5R relative to an anti-Helmholtz
reference while keeping an open working cavity [1]. This paper performs a coil shape ablation: the same eight-coil
array is rebuilt with ﬁve distinct conductor geometries — pyramid (V0), pyramid with radial hedgehog mode (V0-B),
conical pyramid (V1), circular solenoid (V2) and circular solenoid with radial hedgehog mode (V2-B) — plus two
public baselines (triaxial 3-coil Helmholtz XYZ and anti-Helmholtz AH-6), all at equal dissipated power I 2R at
100 kHz. The circular solenoid variants achieve the highest far-ﬁeld attenuation (41.99 dB for V2-A and 43.44 dB
for V2-B at 5R) with the largest wire clearance (19.5 mm and 18.99 mm), at the cost of a smaller cavity ﬁeld
(62.16 µT W−1/2 vs 72.55 for V0-A) and a higher peak gradient than the pyramid. A Monte Carlo study (N = 1000
per variant, ±2% L/C detuning, phase jitter 0.1–5◦) shows that current control is robust (worst case 39.69 dB for V2-
B; the global minimum across the ﬁve variants is 33.32 dB in V1-A, slightly below the H1 = 34 dB criterion) while
open-voltage excitation collapses the attenuation to 5.6–11.37 dB across variants, conﬁrming that independently
driven channels require active current control. The ablation isolates the geometric degrees of freedom that matter:
circular winding beats pyramid for attenuation and clearance, and the compact solenoid V2-A is quadrupole-centred
by the analytic law zpolar + 3 zeq = 0 (Qzz = 0, pure hexadecapolar r−6.00 decay), so it outperforms the parent
pyramid at both 5R and 10R; the radial hedgehog mode adds 1.45–2.22 dB of attenuation but worsens the useful-to-
leakage ﬁgure of merit Bcav/B5R by −5.39 dB (V2-B vs V2-A) and −10.01 dB (V0-B vs V0-A), so it is a central-null
niche (B = 0), not a global improvement; pitch sensitivity is moderate for the centred axial solenoid (2.70 dB from
2.15 to 3.50 mm) and larger for the radial hedgehog mode (7.91 dB).
Keywords: coil geometry ablation; magnetic ﬁeld attenuation; gradient control; Monte Carlo robustness; open-
voltage collapse; Stella Octangula.
1. Introduction
Magnetic ﬁeld shaping is a recurring requirement in magnetic particle imaging (MPI) [2, 3], magnetic hyperthermia
[4, 5], wireless power transfer (WPT) [6, 7], and magnetic sensing [8]. The parent study TC-2026-01 introduced
the Stella Octangula coil array (Conﬁg. A: coaxial vertical, horizontal turns in parallel XY planes, four ascending
+ four descending pyramids) and showed that it suppresses the far ﬁeld by ∼40 dB at 5R relative to an anti-
Helmholtz reference while preserving an open octahedral working cavity [1]. That result, however, was obtained
for a single conductor geometry (the regular tetrahedral pyramid). The present paper asks: how much of the
attenuation and robustness is attributable to the topology, and how much to the conductor shape? All superlative
claims below are restricted to the ﬁve ablation variants unless stated otherwise; the public baselines (XYZ, AH-6)
are references, not ablation candidates.
We perform a controlled ablation of the conductor shape while keeping the eight-coil topology, the octahedral
envelope, the excitation frequency (100 kHz) and the dissipated power ﬁxed. Five geometries are compared: (i) V0,
the parent pyramid; (ii) V0-B, the same pyramid driven in the radial hedgehog mode; (iii) V1, a conical pyramid
(linearly tapered radius); (iv) V2, compact circular solenoids mounted on the eight octahedral faces; and (v) V2-
B, the circular solenoid in the radial hedgehog mode. Two public baselines are included: the triaxial 3-coil
Helmholtz (XYZ) and the anti-Helmholtz AH-6, both established public patterns used as references [9, 10]. This
is a comparative study of winding geometry, not a pure single-factor ablation: moving from the pyramid to the
1Independent Applied Researcher, Madrid, Spain. ORCID: 0009-0009-6913-6954. All geometry deﬁnitions, electromagnetic solvers,
veriﬁcation scripts, and SHA-256 manifests are archived in the accompanying reproducible repository.
JL Costumero Burgos · Eﬀect of Winding Geometry on Far-Field Self-Shielding in a Stella Octangula Array Page 1

Preprint Working Paper · Applied Electromagnetics & Multi-Coil Architectures TC-2026-02 · December 17, 2026
compact solenoid changes the winding shape, the axial extent, the copper mass (424.8 g vs 537.9 g) and RAC
(134.01 mΩ vs 83.72 mΩ) simultaneously.
The contributions are: (1) a quantitative shape ablation at equal power; (2) a gradient audit at three minimum
wire clearances (3, 5, 10 mm); (3) a pitch sweep for the solenoid variants; (4) a Monte Carlo robustness study
separating current control from open-voltage excitation and phase jitter; and (5) an honest physical-limits discus-
sion. The paper is structured as: geometry and methods (Sec. 2, 3), results (Sec. 4), discussion and limits (Sec. 5),
conclusions (Sec. 6).
2. Geometry and Ablation Design
2.1 Single-Source-of-Truth (SSOT) Geometry
All conductor centerlines are generated programmatically from the shared modules core/geometry_core.py (pyra-
mid) and core/circular_coils.py (circular, conical and solenoidal variants), both consuming the same octahe-
dral envelope of edge a and the same eight tetrahedral directions. No geometry is drawn by hand. The ablation
changes the winding geometry on the eight octahedral faces, not the topology: eight coils, four ascending (tip up,
+ sense) and four descending (tip down, − sense). The axial variants (V0-A, V1-A, V2-A) have their turns in
planes parallel to XY, whereas the radial hedgehog variants (V0-B, V2-B) orient the turns perpendicular to the
eight radial diagonals. Figure 1 shows the ﬁve ablation geometries as 3D isometric renders.
Centering justice. The parent pyramid V0-A (frozen geometry of TC-2026-01) and the conical V1-A (inscribed
in its own tetrahedral envelope) have their axial position ﬁxed by the octahedral faces and are not displaced from
it. The compact free cylinders V2-A, by contrast, possess an extra axial degree of freedom whose placement is
optimised analytically by the quadrupole-centering law zpolar + 3 zeq = 0 (Qzz = 0), so V2-A is not penalised for
a placement choice that V0-A/V1-A do not have.
Analytic derivation of the centering law. Under the C3v symmetry of the eight-coil array the four UP
coils carry dipole mz = +Az I at axial positions (zpolar, zeq, zeq, zeq) and the four DOWN coils carry −Az I at
(−zpolar, −zeq, −zeq, −zeq), so the geometric quadrupole per unit current is Qzz /I = 2Az (zpolar + 3zeq), which
vanishes iﬀ zpolar + 3zeq = 0. The C3v symmetry additionally cancels the m = ±1, ±2 quadrupole components,
and the inversion r → −r cancels the odd multipoles l = 1, 3, leaving the pure hexadecapolar r−6 decay.
Figure 1: The ﬁve ablation conductor geometries (3D isometric renders): V0-A pyramid axial, V0-B pyramid hedgehog,
V1-A conical axial, V2-A solenoid axial, V2-B solenoid hedgehog. All share the same eight-coil Stella Octangula topology
and octahedral envelope; only the conductor cross-section and winding law diﬀer.
Figure 2 gives the dimensioned orthographic blueprints (plan XY and elevation XZ, engineering-drawing style)
of the three axial candidates: the free cavity inscribed radius rin = 40.82 mm, the solenoid winding dimensions
r = 18.5 mm, h = 36.55 mm with pitch 2.15 mm (V2-A), and the minimum wire clearances 1.76, 5.39 and 19.5 mm
for V0-A, V1-A and V2-A respectively. Note that the V0-A clearance 1.76 mm is the exterior gap between
adjacent pyramids, whereas the cavity-evaluation sphere (r ≤ 35 mm) lies inside the octahedron of inscribed radius
rin = 40.82 mm, at > 5 mm from every conductor; the two are diﬀerent distances and must not be conﬂated.
2.2 The Five Variants and Two Baselines
• V0-A (pyramid, axial mode): parent geometry; helical winding on the tetrahedral edges, axial mode (+
ascending / − descending).
• V0-B (pyramid, radial hedgehog mode): the eight coils are oriented perpendicular to the eight radial
diagonals (all tips outward), matching the TC-2026-01 Conﬁg. B reference. This is not the same wire geometry
as V0-A: the turns are re-oriented, which explains its larger clearance (10.03 mm vs 1.76 mm for V0-A).
• V1-A (conical pyramid): linearly tapered radius along each edge (conical cross-section), axial mode.
JL Costumero Burgos · Eﬀect of Winding Geometry on Far-Field Self-Shielding in a Stella Octangula Array Page 2

Preprint Working Paper · Applied Electromagnetics & Multi-Coil Architectures TC-2026-02 · December 17, 2026
Figure 2: Dimensioned orthographic blueprints (plan XY, top row; elevation XZ, bottom row) of the three axial candidates:
V0-A pyramid, V1-A cone and V2-A solenoid. Cavity inscribed radius rin = 40.82 mm (dotted circle), solenoid winding
r = 18.5 mm, h = 36.55 mm, pitch 2.15 mm (V2-A), and minimum wire clearances 1.76 / 5.39 / 19.5 mm. Generated from
the SSOT by the reusable template engine/ortho_blueprint.py.
• V2-A (circular solenoid, axial mode): compact circular solenoids of constant radius mounted on the eight
octahedral faces, axial mode, quadrupole-centred by the analytic law zpolar + 3 zeq = 0 (Qzz = 0 to machine
precision, pitch-invariantly), restoring the pure hexadecapolar decay r−6.
• V2-B (circular solenoid, radial hedgehog mode): circular winding in the radial hedgehog mode.
• XYZ (triaxial 3-coil Helmholtz): public baseline, three orthogonal Helmholtz pairs.
• AH-6 (anti-Helmholtz): public baseline, six-coil anti-Helmholtz reference used in TC-2026-01.
2.3 Excitation and Equal-Power Condition
All variants are driven at f = 100 kHz and normalized to the same dissipated power P = 0.6697 W (the TC-2026-
01 target). Here R = 0.10 m is the coil radius scale of the envelope, and kee is the maximum mutual coupling
coeﬃcient between neighbouring coils. Current control forces I 2R equal across variants; open-voltage excitation
lets the current ﬂoat under ±2% L/C detuning and is renormalized to the same power by rescaling the per-channel
currents so that ∑ k |Ik|2Rk = P (the voltage magnitude is then whatever the detuned network demands). The per-
channel current is Irms = 0.79 A for the solenoid variants versus 1.00 A for V0-A, satisfying 8 I 2 rmsRAC = 0.6697 W
across the eight coils. Each solenoid coil carries N = 18 turns of wire radius rw = 0.95 mm, and each channel
is resonated by a series capacitor Ctune = 1/(ω2 0 L) at ω0 = 2πf . The far-ﬁeld reference is the AH-6 ﬁeld at 5R
(BAH6 5R = 123.142 nT), so that att5R = 20 log10(BAH6 5R /B5R) is in dB relative to AH-6.
3. Methods
3.1 Electromagnetic Engine
The ﬁeld is computed with the analytic Biot–Savart segment integral (magpylib [11]), validated against the closed-
form inﬁnite-wire limit. Inductance and mutual inductance use the subdivided Neumann sum [12, 13] (nsub = 6
for self, 4 for mutual). The AC resistance is computed directly by simulacion/em_core.py::r_ac(): the DC
resistance RDC = ρ ℓ/(πr2 w) is evaluated on the exact 3D length ℓ of the polyline centreline (Coil.length), then
JL Costumero Burgos · Eﬀect of Winding Geometry on Far-Field Self-Shielding in a Stella Octangula Array Page 3

Preprint Working Paper · Applied Electromagnetics & Multi-Coil Architectures TC-2026-02 · December 17, 2026
multiplied by the sum of the exact Bessel skin factor and the Ferreira proximity factor (intra- and inter-coil)
[14, 15]. The coupled RLC system is solved in the frequency domain as Z(ω)I = V with scipy.linalg. The
cavity ﬁeld Bcav is the mean | ⃗B| over a grid of radius < 35 mm with wire clearance ≥ 3 mm, normalized by √ P .
3.2 Gradient Audit and Pitch Sweep
The peak gradient |∇B| is audited at three minimum wire clearances (dmin = 3, 5, 10 mm) for the two solenoid
variants. The pitch sweep varies the solenoid pitch from 2.15 mm to 3.50 mm and records RAC and att5R.
3.3 Monte Carlo Robustness
N = 1000 trials per variant with seed ﬁxed; the same perturbation seed is reused across all variants, so the
comparison is paired (identical ±0.2 mm, ±0.5◦, ±2% I and L/C detuning streams applied to every geometry),
not independent per variant. Two excitation models are compared: (i) current control (forced I 2R), and (ii) open
voltage (ﬁxed voltage, free current under ±2% per-channel L/C detuning and a ±2% per-channel voltage-amplitude
perturbation, renormalized to P by rescaling the per-channel currents so that ∑ k |Ik|2Rk = P ). A phase-jitter
sweep (0.1–5◦ per channel) is evaluated on a subsample of 200 trials (the ﬁrst 200 of the 1000), with the exact
complex phasor | ⃗B| =
√
| ⃗Bre|2 + | ⃗Bim|2, removing the 2/π bias of the real-only evaluation; its percentile therefore
carries more sampling noise than the current-control percentiles. The worst case is the 5th percentile of the 5R
attenuation (since B5R is the leakage ﬁeld, the worst case is its 95th percentile). Collisions are checked at each
trial. The preregistered hypothesis H1 (design criterion preregistered in docs/T-000_prerregistro.md of the
accompanying repository) requires a 5R attenuation of at least +34 dB versus the active AH-6 reference (dashed
line in Fig. 8); honestly, V1-A falls slightly below this threshold in the worst case (33.32 dB at p05), while all other
variants clear it.
4. Results
4.1 Far-Field Attenuation and Cavity Field
Table 1 summarizes the seven conﬁgurations. The circular solenoid variants dominate the attenuation: V2-A
reaches 41.99 dB and V2-B 43.44 dB at 5R, versus 38.0 dB for the parent pyramid V0-A and 35.92 dB for the conical
V1-A. The radial hedgehog mode adds 2.22–1.45 dB (V0-B 40.22 vs V0-A 38.0; V2-B 43.44 vs V2-A 41.99) but
reduces the cavity ﬁeld to 0.455× (V2-B 28.27 vs V2-A 62.16) or 0.245× (V0-B 17.74 vs V0-A 72.55) in µT W−1/2,
and worsens the useful-to-leakage ﬁgure of merit Bcav/B5R by −5.39 dB versus V2-A and −10.01 dB versus V0-A
(Table 1, last column): under this ﬁgure of merit the hedgehog mode is a central-null niche (B = 0), not a global
improvement. The public baselines are far weaker: XYZ −5.82 dB and AH-6 0.0 dB (by construction). Range
dependence: the quadrupole-centred V2-A (zpolar + 3 zeq = 0, r−6.00) wins at both 5R and 10R (0.0153 nT, below
V0-A 0.0326). At 10R the absolute leakage ﬁeld of V2-B is the lowest of the three solenoid/pyramid candidates
(0.0129 nT vs V0-A 0.0326 and V2-A 0.0153), so the hedgehog solenoid does not lose at 10R in absolute ﬁeld. The
per-variant 10R attenuation 57.73/56.25/60.81 dB is normalized against each variant’s own in-phase reference and
is therefore not comparable across variants.
Radial decay, the quadrupole-centering law and the 10R transparency. Figure 3 shows the radial far-
ﬁeld decay B(r) from 2R to 10R in log-log scale for V0-A, V1-A, V2-A, V2-B and AH-6, with the real ﬁtted slopes
(5.57, 4.93, 6.0, 6.0). The compact free cylinders V2-A possess an extra axial degree of freedom that is ﬁxed ana-
lytically by the quadrupole-centering law zpolar + 3 zeq = 0, applied pitch-invariantly in core/circular_coils.py.
Had the cylinders instead been anchored naively to the octahedral faces (+3 mm, h = 36.55 mm) without center-
ing, the vertical centres of the UP subnetwork would sit at zUP1 = +62.11 mm and zUP2..4 = −19.54 mm, giving
zUP1 + 3 zUP2 = +3.49 mm ̸= 0 (0.87 mm per coil); that oﬀset would break the quadrupole cancellation and inject
the geometric quadrupole moment per unit current Qzz /I = ∑ i ziAz,i = 134.4 cm3 (an r−4 ﬁeld; multiplying by
I gives the magnetic quadrupole moment in A · m3), retarding the decay from r−6.00 to r−4.82 and producing the
20 dB drop of the uncentered solenoid as the pitch opens (2.15 → 3.50 mm): at the nominal pitch (2.15 mm) the
uncentred solenoid diﬀers from the centred one by only 0.20 dB at 5R and by a factor 2.3× at 10R (0.0355 nT
vs 0.0153 nT). The same naive anchoring explains why V1-A decays as r−4.93 with the exact segment-integrated
Qzz /I = ∑ zmid 1 2 (rmid × dr)z = −123.56 cm3 (versus +0.00 cm3 for the centred V2-A), while the radial V2-B has
a near-zero quadrupole (∥Tquad∥F ≈ 0.23 cm3, Qzz /I = −0.15 cm3, more than 700× smaller than the uncentred
V2-A, arising from the discrete helical pitch/return asymmetry). With the centering law imposed, V2-A annuls
Qzz = 0 and decays with the pure hexadecapolar slope r−6.00 (6.0), reaching B10R = 0.0153 nT and thereby out-
performing V0-A at both 5R and 10R. At 10R the hedgehog solenoid V2-B (0.0129 nT) remains the lowest overall.
JL Costumero Burgos · Eﬀect of Winding Geometry on Far-Field Self-Shielding in a Stella Octangula Array Page 4

Preprint Working Paper · Applied Electromagnetics & Multi-Coil Architectures TC-2026-02 · December 17, 2026
This is the honest transparency limit of the circular geometry: its 5R advantage extends to 10R only because the
quadrupole-centering law closes the residual-multipole gap.
Figure 3: Radial far-ﬁeld decay B(r) from 2R to 10R (log-log) for V0-A (r−5.57), V1-A (r−4.93), V2-A centred (r−6.0),
V2-B (r−6.0) and AH-6 (r−4.00), from direct Biot–Savart evaluations on Fibonacci spheres at 2R, 3R, 5R, 7R and 10R
(not a chord extrapolation). The slope r−α is ﬁtted exclusively on the far-ﬁeld pair (5R, 10R), avoiding the near ﬁeld; a
multi-radius OLS log-log ﬁt over (3R, 5R, 7R, 10R) gives α = 6.0 (R2 = 1.0) for V2-A, conﬁrming the two-point slope. The
quadrupole-centred solenoid V2-A (zpolar + 3 zeq = 0, Qzz = 0) decays with the pure hexadecapolar r−6.00 and outperforms
V0-A at both 5R and 10R; naive face-anchoring without centering would inject Qzz /I = 134.4 cm3 and retard the decay to
r−4.82.
Table 1: Main ablation results at equal power P = 0.6697 W, f = 100 kHz. Bcav is normalized per
√
W (i.e. µT W−1/2).
Bcav/B5R is the useful-to-leakage eﬃciency (cavity ﬁeld per unit 5R leakage ﬁeld), in dB: it is the dimensionless ratio of the
two ﬁelds, both evaluated at the same power P = 0.6697 W, i.e. (Bcav/
√
P )/(B5R/
√
P ), so that the
√
P factors cancel. All
values from metrics_macros.tex (SSOT). †Baseline gap is the Monte Carlo minimum wire clearance (negative = real turn
overlap), not a design clearance: XYZ and AH-6 are idealised coplanar analytic references with an idealised turn overlap
of −1.88 mm (TC-2026-01 convention).
Conﬁg Cu (g) Gap
(mm)
RAC
(mΩ)
Q kee B5R (nT) att5R
(dB)
Bcav
(µT)
Bcav/B5R
(dB)
V0-A (pyr, axial) 537.9 1.76 83.72 41.24 0.00976 1.551 38.0 72.55 91.66
V0-B (pyr, hedgehog) 538.0 10.03 82.43 41.89 0.03993 1.2 40.22 17.74 81.65
V1-A (cone, axial) 420.3 5.39 64.47 51.27 0.01061 1.971 35.92 87.75 91.23
V2-A (circ, axial) 424.8 19.5 134.01 35.91 0.00537 0.98 41.99 62.16 94.31
V2-A (uncentred) 424.8 19.14 134.01 35.91 0.00514 1.002 41.79 60.33 93.85
V2-B (circ, hedgehog) 424.8 18.99 134.01 35.91 0.01784 0.829 43.44 28.27 88.92
XYZ (triaxial) 346.6 -1.88† 258.11 60.5 9e-05 240.585 -5.82 244.09 58.38
AH-6 (anti-Helmholtz) 522.2 -1.88† 106.49 77.17 0.17868 123.142 0.0 96.3 56.12
4.2 Gradient Audit
Figure 4 shows the gradient audit at dmin = 3, 5, 10 mm. For V2-A the peak is 14.482 mT m−1 W−1/2 at
dmin = 3 and 5 mm and 8.769 at 10 mm (−39%), because the larger exclusion distance removes the near-conductor
nodes where the gradient peaks. The value is therefore sensitive to the audit volume. For V2-B the peak is
11.575 mT m−1 W−1/2 at 3 and 5 mm and 11.57 mT m−1 W−1/2 at 10 mm. The circular solenoids thus combine
the highest attenuation with a higher peak gradient than the pyramid (V0-A 5.454, V0-B 6.624): the solenoid
concentrates the winding near the octahedral faces, raising the local |∇B| while suppressing the far ﬁeld. Gradient
is therefore a design trade-oﬀ, not a free win.
JL Costumero Burgos · Eﬀect of Winding Geometry on Far-Field Self-Shielding in a Stella Octangula Array Page 5

Preprint Working Paper · Applied Electromagnetics & Multi-Coil Architectures TC-2026-02 · December 17, 2026
Figure 4: Gradient audit at dmin = 3, 5, 10 mm for the solenoid variants.
4.3 Pitch Sweep
Figure 5 shows the pitch sweep for V2-A and V2-B. For V2-A the attenuation falls from 41.99 dB at 2.15 mm pitch
to 39.29 dB at 3.50 mm — a loss of only 2.70 dB — while RAC falls from 134.01 to 71.88 mΩ (−46%). This −2.70 dB
change of att5R at equal power is entirely the current scaling through RAC: 10 log10(71.88/134.01) = −2.705 dB,
while the self-referenced attenuation att5R,own (42.75–42.76 dB) and the useful-to-leakage ratio Bcav/B5R (94.31–
94.36 dB) remain invariant across the whole sweep. The cavity-invasion limit is set by the real minimum conductor
radius rmin,cav: it falls from 39.3 mm at 2.15 mm to 31.49 mm at 3.50 mm. The valid pitch range without cavity
invasion (protected radius 35 mm plus a 3 mm margin, i.e. rmin,cav ≥ 38 mm) is 2.15–2.75 mm: at 2.75 mm the peak
gradient has risen from 14.482 mT m−1 W−1/2 at 2.15 mm to 17.675 mT m−1 W−1/2, and then jumps by a factor
∼4 to 70.144 mT m−1 W−1/2 at 3.05 mm, where the 3 mm margin is violated (rmin,cav = 35.31 mm); the physical
invasion r < 35 mm begins at 3.09 mm (3.30 mm: rmin,cav = 33.19 mm). For V2-B the attenuation falls from 43.44
to 35.53 dB, a loss of 7.91 dB. Pitch sensitivity is therefore moderate for the centred axial solenoid (2.70 dB) and
larger for the radial hedgehog mode (7.91 dB). The V2-B sweep uses the same nominal Hedgehog excitation as
the tabulated V2-B point, so its anchor reproduces the tabulated value exactly (43.44 = 43.44). The pitch trend
(monotonic, steeper for V2-B) is robust.
4.4 Monte Carlo Robustness
Figure 6 shows the Monte Carlo results. Under current control the worst-case attenuation is 35.0 dB (V0-A), 36.24
(V0-B), 33.32 (V1-A), 38.7 (V2-A) and 39.69 dB (V2-B), all with zero collisions. Under open-voltage excitation the
attenuation collapses: 6.64 dB (V0-A), 6.92 (V0-B), 5.6 (V1-A), 10.1 (V2-A) and 11.37 dB (V2-B). The collapse
is the signature of the ±2% L/C detuning: the open-voltage current ﬂoats and the attenuation drops by 27.72–
29.32 dB relative to current control, almost identically across all ﬁve variants, so the collapse is dominated by the
common detuning mechanism rather than by the conductor shape. The phase-jitter sweep (Fig. 6, right) shows
that V2-B is the most robust at small jitter (39.82 dB at 0.1deg vs 38.63 dB for V2-A) and remains above V2-A
across the whole 0.1–5◦ range (no crossing); all variants share a similar sensitivity of 1.98–2.15 dB per degree.
Figure 7 visualizes the open-loop collapse mechanistically. Panel A compares the | ⃗B| cross-section in the XZ
plane for V0-A, V2-A and V2-B at equal power: the circular solenoid V2-A preserves a strong interior ﬁeld while
the radial hedgehog V2-B collapses it, and both extinguish the exterior leakage. Panel B shows the eight V2-A
channel currents Ik(t) at 100 kHz: under current control all channels are in phase (solid), whereas under open-
JL Costumero Burgos · Eﬀect of Winding Geometry on Far-Field Self-Shielding in a Stella Octangula Array Page 6

Preprint Working Paper · Applied Electromagnetics & Multi-Coil Architectures TC-2026-02 · December 17, 2026
Figure 5: Pitch sweep (2.15–3.50 mm) for V2-A and V2-B: attenuation and RAC. For V2-A the real minimum conductor
radius rmin,cav (green) falls from 39.30 to 31.49 mm; the valid pitch range without cavity invasion (protected radius 35 mm
plus a 3 mm margin, i.e. rmin,cav ≥ 38 mm) is 2.15–2.75 mm (shaded cavity-invasion zone beyond). The peak gradient rises
from 14.482 at 2.15 mm to 17.675 at 2.75 mm and jumps by a factor ∼4 to 70.144 at 3.05 mm, where the 3 mm margin is
violated (rmin,cav = 35.31 mm); the physical invasion r < 35 mm begins at 3.09 mm (3.30 mm: rmin,cav = 33.19 mm).
Figure 6: Monte Carlo robustness: current control vs open-voltage (left) and phase-jitter sensitivity 0.1–5◦ (right).
voltage excitation the ±2% L/C detuning phase-shifts each channel (dashed), breaking the coherent superposition
that produces the self-shielding.
4.5 Comparative Summary
Figure 8 summarizes the seven conﬁgurations across all metrics. Among the ﬁve ablation variants, the circular
solenoid (V2) is the clear winner for attenuation and clearance; the radial hedgehog mode trades cavity ﬁeld for
2.22–1.45 dB; the conical pyramid (V1-A) oﬀers the highest cavity ﬁeld (87.75) and the lowest RAC, while the
parent pyramid (V0-A) keeps the lowest peak gradient. The public baselines are not ablation candidates: XYZ
dominates the absolute cavity ﬁeld (244.09) and also holds the absolute gradient ﬂoor (4.232, below AH-6 5.32),
but neither is a shape alternative to the eight-coil array. No single ablation geometry dominates every metric: the
ablation maps the trade-oﬀ surface for the designer.
5. Discussion and Physical Limits
Power-invariant eﬃciency. The useful-to-leakage ﬁgure of merit Bcav/B5R is power-invariant: V2-A exceeds
V0-A by +2.65 dB in this ratio. In the power-invariant ratio the current cancels identically, so the 0.00 dB
contribution from RAC vanishes; the +2.65 dB decomposes instead into +1.95 dB of genuine geometric shielding
per ampere (the att5R gain at equal power, +3.99 dB, minus the +2.04 dB due to the lower Irms of 0.79 A vs 1.00 A
JL Costumero Burgos · Eﬀect of Winding Geometry on Far-Field Self-Shielding in a Stella Octangula Array Page 7

Preprint Working Paper · Applied Electromagnetics & Multi-Coil Architectures TC-2026-02 · December 17, 2026
Figure 7: Interior ﬁeld structure and open-loop collapse. (A) Interior ﬁeld structure: | ⃗B| in the XZ plane (y=0) for V0-A,
V2-A and V2-B at equal power the coaxial variants (V0-A, V2-A) preserve a strong interior ﬁeld while the radial hedgehog
V2-B collapses it; both extinguish the exterior leakage. (B) Open-loop collapse: the eight V2-A channel currents Ik (t)
at 100 kHz: under current control all channels are in phase (solid), whereas under open-voltage excitation the ±2% L/C
detuning phase-shifts each channel (dashed), breaking the coherent superposition that produces the self-shielding.
for V0-A) plus +0.70 dB of cavity ﬁeld per ampere, summing to +2.65 dB exactly. The Ferreira proximity model
is a 1D planar approximation, approximate for short solenoids (h/2r ∼ 1); a 3D FEM veriﬁcation is pending.
What the ablation isolates. The topology (eight coils, octahedral envelope) is held ﬁxed; the winding geometry
changes on the eight octahedral faces, which simultaneously alters the winding shape, the axial extent, the copper
mass and RAC (a coupled comparative study, not a pure single-factor ablation). The circular solenoid wins on
attenuation (41.99 vs 38.0 dB) and clearance (19.5 vs 1.76 mm) even though it uses less copper (424.8 g vs 537.9 g):
the circular cross-section spreads the current more uniformly and keeps the winding farther from the cavity,
reducing the leakage without adding mass. The conical V1 has the lowest 5R attenuation of the ablation variants
but the highest cavity ﬁeld and the lowest RAC. The radial hedgehog mode is a trade: +1.45 dB attenuation (V2)
or +2.22 dB (V0) for a cavity ﬁeld reduced to 0.455× (V2-B/V2-A) or 0.245× (V0-B/V0-A) and a useful-to-leakage
ﬁgure of merit Bcav/B5R worsened by −5.39 dB (V2) or −10.01 dB (V0): under this ﬁgure of merit the hedgehog
mode is a central-null niche (B = 0), not a global improvement.
Quadrupole-centering law. The compact free cylinders V2-A possess an extra axial degree of freedom that
V0-A/V1-A (position ﬁxed by the octahedral faces) do not have; it is ﬁxed analytically by zpolar +3 zeq = 0, applied
pitch-invariantly (Section 4). With the law imposed, V2-A annuls Qzz = 0, decays with the pure hexadecapolar
r−6.00 (6.0) and reaches B10R = 0.0153 nT, outperforming V0-A at both 5R and 10R. The same naive anchoring
explains why V1-A decays as r−4.93 (exact segment-integrated Qzz /I = −123.56 cm3 versus +0.00 cm3 for the
centred V2-A; the residual quadrupole, together with V1-A’s higher current at equal power RAC = 64.47 mΩ
explains the factor ∼1.8 in B10R relative to the uncentred solenoid, 0.065 nT vs 0.0355 nT, whereas against the
centred V2-A (0.0153 nT) the factor is ∼4.2). The same exact segment-by-segment integral gives ∼+134.4 cm3 for
the uncentred solenoid. The radial V2-B has a near-zero quadrupole (∥Tquad∥F ≈ 0.23 cm3, Qzz /I = −0.15 cm3,
more than 700× smaller than the uncentred V2-A), arising from the discrete helical pitch/return asymmetry.
Open-voltage collapse. The open-voltage result (6.64 dB for V0-A, 11.37 dB for V2-B) conﬁrms the TC-2026-
01 ﬁnding that independently driven channels require active current control: under ﬁxed voltage the ±2% L/C
JL Costumero Burgos · Eﬀect of Winding Geometry on Far-Field Self-Shielding in a Stella Octangula Array Page 8

Preprint Working Paper · Applied Electromagnetics & Multi-Coil Architectures TC-2026-02 · December 17, 2026
Figure 8: Comparative summary of the seven conﬁgurations across attenuation, gradient, cavity ﬁeld and robustness.
Table 2: Multipole veriﬁcation per coil (SSOT, scripts/t199_multipolos.py). Norms of the dipole |m|/I (in cm2), the
traceless quadrupole tensor ∥Tquad∥F and Qzz /I =
∑
zmid 1 2 (rmid × dr)z (in cm3) and the full octupole tensor ∥Toct∥F (in
cm4). The tensors are symmetrised exactly before the norms are taken: the quadrupole as Qsym = 1 2 (Q + QT) minus its
trace, and the octupole as the mean over the six index permutations minus its traces (a fully symmetric traceless tensor
of seven components). The centred V2-A has ∥Tquad∥F = 0.00 exactly (zpolar + 3 zeq = 0); the uncentred solenoid has
the arithmetic closure 2 × 0.349 cm × 192.56 cm2 = +134.42 cm3 (Az = 18 πr2, r = 18.5 mm). Inversion r → −r cancels
all odd multipoles l = 1, 3; the C3v symmetry cancels the m = ±1, ±2 quadrupole components. V2-B is driven with
the true Hedgehog polarity (I = ±1 per subnetwork), giving ∥Toct∥F = 0.00 exactly by inversion symmetry. The small
residual dipole (1.05–1.20 cm2) and octupole of V0-A/V1-A arise from the radial return segment at ﬁxed azimuth in the
conical/pyramidal windings; they are small enough that at 5R–10R the l = 2, 4 multipoles dominate, with the r−3 dipole
emerging only at r ≫ 10R.
Conﬁg |m|/I ∥Tquad∥F Qzz /I ∥Toct∥F
V0-A (pyramid) 1.05 74.3 +6.83 166.0
V1-A (cone) 1.20 180.2 −123.56 95.7
V2-A (uncentred) 0.00 164.6 +134.42 0.4
V2-A (centred) 0.00 0.00 +0.00 0.0
V2-B (radial solen.) 0.00 0.23 −0.15 0.0
detuning lets the current ﬂoat and the attenuation drops by 27.72–29.32 dB. The drop is nearly identical across
all ﬁve variants, so it is a property of the open-voltage excitation mode rather than of the conductor shape. This
is a robustness statement, not a defect: it quantiﬁes the control bandwidth needed.
Series connection for ﬁxed static operation. For a ﬁxed static operating point (static antiparallel excitation
without reconﬁguration), connecting the eight coils in series imposes an identical current through every coil by
construction and therefore avoids the open-voltage collapse entirely at the cost of losing per-channel independent
control and increasing the excitation voltage by a factor of eight. The active current-control requirement (Ctrl-I)
thus applies speciﬁcally to multichannel arrays excited independently; a series-connected array is intrinsically
current-balanced and needs no per-channel control loop. This series option is not simulated here and does not
include parasitic capacitances.
JL Costumero Burgos · Eﬀect of Winding Geometry on Far-Field Self-Shielding in a Stella Octangula Array Page 9

Preprint Working Paper · Applied Electromagnetics & Multi-Coil Architectures TC-2026-02 · December 17, 2026
Honest limits. (i) The analysis is quasi-static at 100 kHz; parasitic capacitance and MHz self-resonance are
not modeled. (ii) The proximity correction uses the Ferreira model [14], valid for closely spaced round wires but
approximate for the triangular pitch. (iii) The cavity ﬁeld is a mean over a grid, not a point value; local hot spots
are higher. (iv) The phase-jitter model assumes independent per-channel phases, not a correlated drift. (v) No
thermal model is included; at P = 0.6697 W heating is expected to be small, and the thermal limit only appears
when scaling to ﬁelds of 1–10 mT (since P ∝ B2), where the copper masses (537.9–424.8 g) imply signiﬁcant
dissipation. (vi) The ±2% L/C detuning is a model assumption, not a measured tolerance; the open-voltage
collapse magnitude scales with it. (vii) The Monte Carlo median B5R under current control is shifted above the
nominal deterministic value for the solenoid variants (V2-A 0.98 nominal vs a higher MC median), so the tabulated
nominal B5R is not the typical detuned case. (viii) The quadrupole-centred V2-A (zpolar + 3 zeq = 0, r−6.00) wins
at both 5R and 10R (0.0153 nT, below V0-A 0.0326 nT); at 10R the absolute leakage ﬁeld of V2-B (0.0129 nT) is
the lowest overall, and the per-variant 10R attenuation ﬁgures are normalized against diﬀerent in-phase references
and are not cross-comparable.
Prior art and originality. The triaxial 3-coil Helmholtz and the anti-Helmholtz reference are established public
patterns [6, 9, 10]. The exact eight-coil Stella Octangula coil conﬁguration with the ablation of conductor shape
is, to our knowledge, original: no public study was found combining the Stella Octangula topology with a shape
ablation at equal power.
Design-selection map. Table 3 translates the measured trade-oﬀs into a compact design-selection map for
the Stella Octangula family. The map is restricted to the metrics actually modeled in this study (no unmodeled
applications are promised).
Table 3: Design-selection map for the Stella Octangula family (all values from the SSOT summary_metrics.json).
Design objective Recommended geometry Key measured trade-oﬀ
Best useful-to-leakage ratio
(Bcav/B5R), gradient & manu-
facturability
V2-A (coaxial solenoids) 41.99 dB at 5R, clearance 19.5 mm, copper
424.8 g; recommended for high localised-
gradient applications (e.g. MPI), whereas
V0-A oﬀers the lowest peak gradient
(5.454 mT m−1 W−1/2)
Maximum cavity ﬁeld per watt & low-
est AC loss
V1-A (coaxial cones) Bcav = 87.75 µT W−1/2, RAC = 64.47 mΩ
Extreme far-ﬁeld shielding / central-
null cavity (tighter phase budget)
V2-B (radial hedgehog) 43.44 dB at 5R, B10 = 0.0129 nT, cavity
0.455× of V2-A
Uniform interior ﬁeld without far-
ﬁeld EMI constraint
XYZ (triaxial Helmholtz base-
line)
Bcav = 244.09 µT W−1/2, gradient ﬂoor 4.232
6. Conclusions
A controlled shape ablation of the Stella Octangula coil array shows that, among the ablation variants, the circular
solenoid winding (V2) maximizes far-ﬁeld attenuation (41.99–43.44 dB at 5R) and wire clearance (19.5–18.99 mm),
while the conical pyramid (V1-A) maximizes the cavity ﬁeld (87.75 µT W−1/2) and the parent pyramid (V0-A)
keeps the lowest peak gradient (5.454). The compact solenoid V2-A, quadrupole-centred by the analytic law
zpolar + 3 zeq = 0 (Qzz = 0, pure hexadecapolar r−6.00 decay), wins at both 5R and 10R (0.0153 nT); naive
face-anchoring without centering would inject Qzz /I = 134.4 cm3 and retard the decay to r−4.82. The radial
hedgehog mode adds 2.22–1.45 dB at a cavity ﬁeld reduced to 0.245–0.455× and a useful-to-leakage ﬁgure of merit
Bcav/B5R worsened by −10.01–−5.39 dB: it is a central-null niche (B = 0), not a global improvement. Monte
Carlo robustness separates current control (worst case 39.69 dB, the p05 of V2-B; the global minimum across the
ﬁve variants is 33.32 dB in V1-A, slightly below the H1 = 34 dB criterion) from open-voltage excitation (collapse
to 5.6–11.37 dB), conﬁrming that independently driven channels require active current control. Pitch sensitivity is
moderate for the centred axial solenoid (2.70 dB) and larger for the radial hedgehog mode (7.91 dB). These results
give the designer a clear geometry–performance map for the Stella Octangula family.
Decoupling the hexadecapolar self-shielding from the pyramidal geometry enables the use of standard circular
solenoid windings with 19.5/1.76 ≈ 11× larger wire clearance at equal power, without sacriﬁcing far-ﬁeld suppres-
sion. Both quantities are the same magnitude in the two variants: the minimum wire-to-wire clearance between
adjacent coils. Future work is limited to three standard steps: 3D FEM veriﬁcation of eddy currents at the solenoid
pitch, Litz-wire optimization for the AC loss budget, and dynamic multichannel conforming of the winding.
JL Costumero Burgos · Eﬀect of Winding Geometry on Far-Field Self-Shielding in a Stella Octangula Array Page 10

Preprint Working Paper · Applied Electromagnetics & Multi-Coil Architectures TC-2026-02 · December 17, 2026
Declarations
Funding. This independent research received no external funding. Conﬂicts of interest. The author declares no
conﬂicts of interest. License and publication model. Defensive open publication: the manuscript, ﬁgures and
documentation are released under CC-BY-4.0 and the source code under MIT (see LICENSE). Deterministic audit
and independent recomputation. All reported numbers are generated deterministically from the Single-Source-
of-Truth summary_metrics.json via metrics_macros.tex (zero hardcoded values), and were independently re-
computed (18/18 checks) before compilation. The study’s bibliographic base (kb/sources_and_references.yaml)
contains 55 references, all veriﬁed live against the CrossRef API (55/55 DOIs); 15 of them are cited directly in
this manuscript.
Data and Code Availability
All code, geometry SSOT, simulation outputs, ﬁgures and this manuscript are available in the public reposi-
tory github.com/jlcostumero/Tetra-Coil-Shape-Ablation (study path studies/TC-2026-02_ablacion_forma/ of
Tetra-Coil-Research). The parent paper is [1].
References
[1] José Luis Costumero Burgos. Self-shielded stella octangula coil array: Far-ﬁeld suppression with an open work-
ing cavity and current-control requirements, 2026. Parent study of TC-2026-02 (Fork A: Coil Shape Ablation).
AIRR.SCIENCE, ARR-2026-4R82ZJE6HS99GR3K, v1 (2026-12-16); Zenodo Concept DOI: 10.5281/zen-
odo.25249330.
[2] T. F. Sattel, M. Erbe, and T. M. Buzug. Optimization of circular current distributions for magnetic ﬁeld
generation in mpi - a comparison of the selection ﬁeld coil and the drive ﬁeld coil geometry. In Magnetic
Particle Imaging (Springer Proceedings in Physics), pages 313–318, 2012.
[3] C. Liang, Z. Zhou, Y. Fang, and C. Hu. A quadra-layered multipole moment heating ﬁlm with self-cancellation
of magnetic ﬁeld. IEEE Transactions on Magnetics, 56(12):1–11, 2020.
[4] Silvio Dutz and Rudolf Hergt. Magnetic particle hyperthermia - a promising tumour therapy? Nanotechnology,
25(45):452001, 2014.
[5] Boubker Mehdaoui, Anca Meﬀre, Julian Carrey, Sébastien Lachaize, Lise-Marie Lacroix, Michel Gougeon,
Bruno Chaudret, and Marc Respaud. Optimal size of nanoparticles for magnetic hyperthermia - a combined
theoretical and experimental study. Advanced Functional Materials, 2011.
[6] A. Kurs, A. Karalis, R. Moﬀatt, J. D. Joannopoulos, and M. Soljacic. Wireless power transfer via strongly
coupled magnetic resonances. Science, 317(5834):83, 2007.
[7] A. Elkhouly, Y. Yang, et al. Transmitter coil design for resonant wireless power transfer. In 2016 IEEE PELS
Workshop on Emerging Technologies - Wireless Power Transfer (WoW), pages 1–5, 2016.
[8] Hua Li, Shu-Lin Zhang, Chao-Xiang Zhang, Xiang-Yan Kong, and Xiao-Ming Xie. An eﬃcient calibra-
tion method for squid measurement system using three orthogonal helmholtz coils. Chinese Physics B,
25(6):068501, 2016.
[9] K. Murano, A. Shiokawa, and Y. Kami. Three directional helmholtz coils for a low frequency-magnetic-ﬁeld
immunity test. In 1999 International Symposium on Electromagnetic Compatibility, 1999.
[10] Liangguang Yue, Defu Cheng, Yi Wang, Mingchao Wang, and Jing Zhao. A comprehensive calibration method
for non-orthogonal error and scale factor error of triaxial coil systems. Review of Scientiﬁc Instruments, 92,
2021.
[11] M. Ortner and J. Coliado Bandeira. Magpylib - a free python package for magnetic ﬁeld computation.
SoftwareX, 11:100466, 2020.
[12] Y. K. Chan. A simpliﬁed neumann’s formula for calculation of inductance of spiral coil. In 8th International
Conference on Power Electronics and Variable Speed Drives, pages 69–73, 2000.
[13] E. B. Rosa and L. C. Cohen. The mutual inductance of two circular coaxial coils of rectangular section.
Bulletin of the Bureau of Standards, 2(3):359, 1906.
JL Costumero Burgos · Eﬀect of Winding Geometry on Far-Field Self-Shielding in a Stella Octangula Array Page 11

Preprint Working Paper · Applied Electromagnetics & Multi-Coil Architectures TC-2026-02 · December 17, 2026
[14] J. A. Ferreira. Eddy currents in conductors. In Electromagnetic Modelling of Power Electronic Converters,
pages 49–65. 1989.
[15] J. A. Ferreira. Improved analytical modeling of conductive losses in magnetic components. IEEE Transactions
on Power Electronics, 9(1):127–131, 1993.
JL Costumero Burgos · Eﬀect of Winding Geometry on Far-Field Self-Shielding in a Stella Octangula Array Page 12

# Self-Shielded Stella Octangula Coil Array: Far-Field Suppression with an Open Working Cavity and Current-Control Requirements

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-4R82ZJE6HS99GR3K/](https://airr.science/papers/ARR-2026-4R82ZJE6HS99GR3K/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-4R82ZJE6HS99GR3K/ARR-2026-4R82ZJE6HS99GR3K-v1.pdf](https://airr.science/papers/ARR-2026-4R82ZJE6HS99GR3K/ARR-2026-4R82ZJE6HS99GR3K-v1.pdf)
- **AIRR Identifier:** `ARR-2026-4R82ZJE6HS99GR3K` (`v1`) · **Date:** `2026-12-16` · **License:** `CC-BY-4.0`
- **Authors:** José Luis Costumero Burgos
- **Subjects:** Electromagnetism
- **Keywords:** computational electromagnetics, Stella Octangula, self-shielded coil array, hexadecapolar cancellation, Biot-Savart, Monte Carlo tolerance analysis
- **AIRR-RATING-1.4 Screening:** 5.35/10 (5★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20264r82zje6hs99gr3k.v1](https://n2t.net/ark:/77985/a1arr20264r82zje6hs99gr3k.v1)

## How to Cite

> José Luis Costumero Burgos (2026). Self-Shielded Stella Octangula Coil Array: Far-Field Suppression with an Open Working Cavity and Current-Control Requirements. AIRR.SCIENCE, ARR-2026-4R82ZJE6HS99GR3K (v1). https://airr.science/papers/ARR-2026-4R82ZJE6HS99GR3K/

```bibtex
@article{arr_2026_4r82zje6hs99gr3k,
  author  = {José Luis Costumero Burgos},
  title   = {{Self-Shielded Stella Octangula Coil Array: Far-Field Suppression with an Open Working Cavity and Current-Control Requirements}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-4R82ZJE6HS99GR3K (v1)},
  url     = {https://airr.science/papers/ARR-2026-4R82ZJE6HS99GR3K/},
}
```

## Abstract

Air-core multi-coil systems typically trade off accessible working volume, useful interior magnetic field, channel isolation, and stray far-field suppression. We present a preregistered, deterministic electromagnetic study at f0 = 100 kHz of a single-layer eight-coil air-core array wound on the exterior pyramids of a Stella Octangula (a = 100 mm, dihedral 70.5288 deg, 18 turns/pyramid, 537.9 g Cu) surrounding an unobstructed central octahedral cavity (r_in = 40.82 mm). In the primary coaxial XY-plane topology (Config. A, 4 UP +Z [CCW] and 4 DOWN -Z [CW]), antiparallel Dark-Mode excitation suppresses the net dipole by 99.94%, yielding hexadecapole-dominated far-field decay (r^-5.57, 99.5% energy in l = 4 at 5R) with +42.25 dB (5R) and +57.73 dB (10R) ideal attenuation relative to its in-phase dipolar mode. Benchmarked at equal coil-only AC copper dissipation (P = 0.6697 W) against radial eight-diagonal (Config. B), triaxial XYZ, and zero-dipole anti-Helmholtz (AH-6, AH-2) arrays, Config. A cuts 5R stray field by +38.00 dB ideally (+35.04 dB at p95 over N = 1000 Monte Carlo trials) relative to active AH-6. Unified N = 1000 Monte Carlo and zero-shared-code audits establish two mandatory engineering requirements: closed-loop per-channel current-and-phase control and central coaxial current return inside every pyramid.

## Full Text

Preprint Working Paper · Applied Electromagnetics & Multi-Coil Architectures

TC-2026-01 · December 15, 2026

WORKING PAPER SERIES · COMPUTATIONAL ELECTROMAGNETICS & COIL ARCHITECTURES ·
TC-2026-01
Date: December 15, 2026 · Preprint Draft v1.4 (Camera-Ready TRL 2–3 Study) · License: CC-BY-4.0

Self-Shielded Stella Octangula Coil Array: Far-Field
Suppression with an Open Working Cavity and
Current-Control Requirements
José Luis Costumero Burgos1
Independent Applied Electromagnetics Research · Madrid, Spain
December 15, 2026

Abstract. Air-core multi-coil systems typically trade oﬀ accessible working volume, useful interior magnetic ﬁeld,
channel isolation, and stray far-ﬁeld suppression. We present a preregistered, deterministic electromagnetic study
at f0 = 100 kHz of a single-layer eight-coil air-core array wound on the exterior pyramids of a Stella Octangula
(a = 100 mm, dihedral 70.5288◦ , 18 turns/pyramid, 537.9 g Cu) surrounding an unobstructed central octahedral
cavity (rin = 40.82 mm). In the primary coaxial XY -plane topology (Conﬁg. A, 4 UP +Z [CCW] and 4 DOWN −Z
[CW]), antiparallel Dark-Mode excitation suppresses the net dipole by 99.94%, yielding hexadecapole-dominated farﬁeld decay (r−5.57 , 99.5% energy in l = 4 at 5R) with +42.25 dB (5R) and +57.73 dB (10R) ideal attenuation relative
to its in-phase dipolar mode. Benchmarked at equal coil-only AC copper dissipation (P = 0.6697 W) against radial
eight-diagonal (Conﬁg. B), triaxial XYZ, and zero-dipole anti-Helmholtz (AH-6, AH-2) arrays, Conﬁg. A cuts 5R
stray ﬁeld by +38.00 dB ideally (+35.04 dB at p95 over N = 1000 Monte Carlo trials) relative to active AH-6. While
radial Hedgehog attains lower raw 5R stray ﬁeld (1.200 vs. 1.551 nT), it√collapses its cavity ﬂux density to 19.1%;
Conﬁg. A preserves 4.1× stronger cavity ﬂux density (72.6 vs. 17.7 µT/ W), 3.3× higher focus contrast (160.4×),
and 4.1× better inter-channel isolation (9.8×). Uniﬁed N = 1000 Monte Carlo and zero-shared-code audits establish
two mandatory engineering requirements: (i) closed-loop per-channel current-and-phase control (open-loop voltage
drive fails at p05 = +11.23 dB < 12 dB, whereas ±2.0◦ phase jitter still retains +35.8 dB), and (ii) central coaxial
current return inside every pyramid (outer-edge return degrades 5R attenuation to +29.33 dB). Active/passive AC
coupling to nested a/2 sub-tetrahedra yields kext–int = 0.0959 and 47.2% co-resonant eﬃciency, though the +149.3%
dual-band separation is geometric rather than coupling-induced mode splitting (12.3% < 15%, partially conﬁrming
H3). A bounded 64-pyramid Level 2 check conﬁrms collision-free tiling and 99.93% dipole suppression. Dedicated
limitations cover tight 1.39–1.76 mm clearances, XYZ superiority in uniform ﬁelds, the ﬁlamentary Y = 0 model
without distributed Cp , and absence of benchtop validation.
Keywords: Stella Octangula coil array, Dark-Mode magnetic conﬁnement, hexadecapolar far-ﬁeld cancellation,
coaxial pyramidal windings, AC proximity losses, Monte Carlo phase budget, isotropic vector matrix (IVM).

1

Introduction and Related Work

Three-dimensional multi-coil electromagnetic systems are essential across magnetic microrobotic actuation [18, 29,
37], strongly coupled and omnidirectional resonant wireless power transfer (WPT) [5, 15, 19], magnetoinductive
(MI) waveguiding [35, 38], and inductive excitation of magnetic nanoparticles [9, 17, 24]. Across these domains,
designers confront a persistent coupling among four engineering goals: (i) usable magnetic ﬁeld and gradient inside
an accessible central workspace, (ii) conﬁnement of external stray ﬂux to satisfy electromagnetic compatibility and
low-frequency human-exposure limits (where ICNIRP 2010 [13] spans 1 Hz–100 kHz, placing f0 = 100 kHz at its
upper ceiling), (iii) low mutual cross-talk among independently driven channels, and (iv) control of AC winding
losses governed by skin and proximity eﬀects at f0 = 100 kHz [8, 11].
Conventional triaxial Helmholtz and modiﬁed Maxwell cages provide high spatial uniformity or controlled locomotion gradients inside the central working volume [29], but their net magnetic dipole produces a slow r−3
far-ﬁeld decay unless secondary active-shielding windings are added (as in actively shielded MRI gradient and
atomic-magnetometry coils under IPC G01R 33/385–33/3875, or self-shielded multipolar WPT windings). Conversely, multi-coil robotic manipulation arrays such as the eight-coil stationary OctoMag [18] and six-coil mobile
BigMag [37] achieve strong localized gradients by incorporating soft-ferromagnetic cores; however, ferromagnetic
cores introduce saturation nonlinearity, remanence, and severe hysteresis/eddy-current core losses when operated
1 Independent Applied Researcher, Madrid, Spain. ORCID: 0009-0009-6913-6954. All geometry deﬁnitions, electromagnetic solvers,
veriﬁcation scripts, and SHA-256 manifests are archived in the accompanying reproducible repository.

JL Costumero Burgos · Self-Shielded Stella Octangula Coil Array

Page 1


Preprint Working Paper · Applied Electromagnetics & Multi-Coil Architectures

TC-2026-01 · December 15, 2026

in alternating ﬁelds around 100 kHz. Air-core resonant WPT systems span strongly coupled uniaxial helices [19],
three-axis orthogonal loop transmitters [5], double-toroidal omnidirectional helices [15], and planar multi-coil or
overlapping spiral arrays [16, 26]. In the patent literature across IPC classes H01F, H02J 50/, A61N, H01Q, G01S,
and H05H, prior art covers orthogonal substrate-integrated inductors [2], decoupled triaxial core windings [39],
orthogonal WPT antenna arrays [23], 3D phased WPT coil arrays [42], multi-coil magnetotherapy and focused
RF hyperthermia systems [31, 41], and radiating polyhedral or tetrahedral antenna/radar arrays [21, 28]. Within
this landscape, the speciﬁc contribution studied here is a single-layer, modular air-core Stella Octangula topology
of coaxial XY -plane pyramidal helices that achieves intrinsic hexadecapolar self-shielding without a dedicated
outer shielding shell, while preserving an open central octahedral cavity and optional nested a/2 active/passive
sub-tetrahedra.
Three additional research threads inform the physical framing of this work—each cited strictly within its true
physical scope:
1. Polyhedral cusp and Dark-Mode conﬁnement: Polywell electrostatic-inertial fusion devices [3, 4, 27]
(see also the brief conference summary [32]) employ DC polyhedral opposing-face coils with radial dipole
axes (topologically analogous to our radial Conﬁg. B Hedgehog variant) primarily for internal plasma cusp
conﬁnement. Here we translate multipolar external cancellation to an air-core 100 kHz inductive array and
benchmark coaxial XY (Conﬁg. A) against radial 8-diagonal (Conﬁg. B) topologies quantitatively.
2. Magnetoinductive (MI) coupling and resonant chains: Coupled resonant loops support quasistatic MI
dispersion bands whose bandwidth scales with mutual coupling k [34–36, 38, 40] (and hybridize with retarded
EM waves as MI polaritons at high frequencies [33]). In the present paper, quasistatic MI theory guides our
analysis of active/passive inductive energy transfer (kext–int ) and inter-channel isolation (kext–ext ) in Level 1,
while a full 3D quasistatic MI dispersion calculation on the 64-pyramid Level 2 isotropic vector matrix (IVM)
lattice is explicitly reserved for future work.
3. Octet-truss geometry, planar fractal inductors, and AC loss models: The space-ﬁlling tetrahedron–
octahedron (IVM/octet-truss) lattice is widely studied in structural mechanics [6, 10], whereas Sierpinski
and fractal electromagnetic structures have been explored primarily in 2D planar antennas, inductors, and
single planar WPT loops [1, 7, 14, 20]. Analytical AC loss formulations cover planar/layered and toroidal
windings [8, 11, 43], while analytical cell-based winding self-capacitance modeling is treated in [22]. Finally,
magnetic hyperthermia studies [9, 17, 24] operate at 10–30 mT (above the √
100 kHz ICNIRP 2010 ceiling, into
the RF band); as quantiﬁed in Section 5, an air-core array yielding 72.6 µT/ W requires ∼ 19.0 kW continuous
power to reach 10 mT in air, so clinical hyperthermia is not claimed as a direct air-core application.

1.1

Preregistered Hypotheses and Adversarial Audit Extensions

To prevent post-hoc metric selection, three quantitative hypotheses and falsiﬁcation thresholds were frozen prior
to full simulation (protocol T-000 §2) at f0 = 100 kHz and matched AC copper dissipation P = 0.6697 W, and
subsequently stress-tested with stricter baselines during the Block 0 adversarial audit (T-000 §4):
• H1 (Cavity Gradient and Spatial Focus vs. XYZ): In the open cavity (r < 35 mm, 100% free air, wire
exclusion dmin ≥ 3 mm), the coaxial Dark-Mode array √
(Conﬁg. A, 8 ch., mode O-0) achieves at least +25%
higher normalized peak scalar-ﬁeld gradient ∥∇|B|∥peak / P or focus-to-background contrast than triaxial XYZ
baselines (3 ch.) at equal I 2 RAC (extended in Block 0 to equal-copper-mass, thick-wire, and equal-volume XYZ
variants).
• H2 (Far-Field Dark-Mode Conﬁnement, Internal Retention, and Tolerance Robustness): Antiparallel Dark-Mode excitation (4 UP + 4 DOWN) achieves ≥ 20 dB ideal far-ﬁeld attenuation at 5R (0.50 m)
relative to its in-phase dipolar reference, retains internal cavity ﬂux density ≥ 30% of the in-phase mode (refutation threshold < 20%), and maintains ≥ 12 dB attenuation at the 95% exceedance level (p05 of attenuation,
equivalently p95 worst-case stray ﬁeld) under ±2% electrical tolerances. In Block 0, this test was hardened by
adding simultaneous ±0.2 mm/ ± 0.5◦ mechanical perturbations and zero-net-dipole anti-Helmholtz baselines
(AH-6, AH-2), and in this paper extended to N = 1000 trials with 95% bootstrap conﬁdence intervals and an
explicit phase-jitter sweep.
• H3 (Active/Passive AC Coupling and Spectral Splitting): Nested a/2 sub-tetrahedra (mode O-2)
achieve kext–int ≥ 0.05, reproducible time-domain active/passive beating envelope under ±2% tolerances, and
a spectral separation ∆f /f0 ≥ 15%. Crucially, our adversarial audit explicitly separates coupling-induced
co-resonant mode splitting from geometric dual-band separation (a vs. a/2), leading to an honest partially
conﬁrmed verdict.
This paper is strictly bounded to theoretical and numerical characterization (TRL 2–3). Physical prototyping, VNA/LCR impedance extraction, and ﬂuxgate benchtop mapping are reserved for a separate experimental
companion study.
JL Costumero Burgos · Self-Shielded Stella Octangula Coil Array

Page 2


Preprint Working Paper · Applied Electromagnetics & Multi-Coil Architectures

TC-2026-01 · December 15, 2026

2

Geometry, Winding Architecture, and Mandatory Constructive Requirements

2.1

Single-Source-of-Truth (SSOT) Stella Octangula Geometry

All CAD renders, vector orthographic projections, and Biot–Savart / Neumann electromagnetic solvers consume identical 3D conductor centerlines generated programmatically from a single deterministic module
(core/geometry_core.py). A regular octahedron of edge a = 100 mm√ (characteristic half-edge/midradius
rmid = a/2 = 50 mm, exact face-to-center inscribed sphere radius rin = a/ 6 = 40.82 mm) is augmented on its
eight triangular faces by eight regular tetrahedral pyramids of identical edge a, forming a Stella Octangula with
characteristic radius R = 100 mm and exact tetrahedral dihedral angle θd = arccos(1/3) = 70.5288◦ . Due to the
slight axial base lift of the helical turns, the true unobstructed wire-surface clearance radius inside Conﬁg. A is
42.63 mm, fully containing the open evaluation sphere (reval = 35 mm).
Each pyramid houses an 18-turn pyramidal helix of solid copper wire (rw = 0.95 mm, turn pitch 3.69 mm). Two
distinct winding orientations are evaluated on the exact same eight tetrahedral cells (Figures 1 and 3):
• Conﬁg. A (Coaxial XY -Plane Array, Primary Architecture): Every winding turn lies strictly parallel to
the global XY plane, tapered linearly from the pyramid base toward its apex. Four pyramids have their helical
axes pointing +Z (counter-clockwise winding, UP sublattice) and four point −Z (clockwise winding, DOWN
sublattice). All eight magnetic dipole axes are collinear with ±ẑ. Its wire-surface margin to the tetrahedral
cell wall is 1.76 mm, while its direct surface-to-surface wire-to-wire gap between adjacent pyramids is 8.12 mm.
• Conﬁg. B (Radial Eight-Diagonal Array, Reference Variant): Each pyramidal
√ coil is wound perpendicular to the body diagonal √
connecting the origin to its pyramid apex ((±1, ±1, ±1)/ 3 in the canonical cubic
frame, rotated so [1, 1, 1]/ 3 ∥ +ẑ in the C3v global frame of Figures 1 and 3), yielding eight radial dipole
axes with a 10.03 mm inter-pyramid wire-to-wire gap. Three excitations are evaluated: Hedgehog (all 8 dipoles
pointing radially outward), Alterno (4 outward UP, 4 inward DOWN), and Dipolar-Z (polarized to maximize
+ẑ dipole projection).
Three modular states of the central octahedral cavity are deﬁned (Figure 2): O-0 (Open Hollow Cavity),
100% unobstructed air inside r < 35 mm; O-1 (Central Octahedral Coil), a single 14-turn horizontal XY
coil (rw = 0.85 mm, linear scale 0.72, exterior seam return) with 10.58 mm cell-wall margin; and O-2 (Nested
a/2 Sub-Tetrahedra), eight scaled sub-pyramids (10 turns each, rw = 0.58 mm, 1.39 mm cell-wall margin) used
exclusively for active/passive AC induction (H3).

2.2

Resource Accounting Across Compared Architectures

Fair electromagnetic benchmarking requires explicit disclosure of channel count, copper mass, mechanical clearances, and AC winding resistance across every tested baseline (Table 1). Because Conﬁg. A and Conﬁg. B employ
8 independently regulated channels (≈ 537.9 g Cu) whereas triaxial XYZ uses 3 channels and anti-Helmholtz gradiometers
P 2use 6 (AH-6) or 2 (AH-2) channels, every simulation normalizes total coil AC copper dissipation to
RAC,i = 0.6697 W (corresponding to Inom = 1.00 A RMS in Conﬁg. A) while explicitly noting both
P = i Irms,i
the channel-overhead disparity and the idealized equal-radius geometry of the XYZ and AH-6 reference coils.
Table 1: Geometric, mechanical, and electrical resource accounting at f0 = 100 kHz across all eight evaluated Level 1
architectures (equal AC coil dissipation P = 0.6697 W).
Architecture

Ch. Cu [g] Clearance [mm] RAC /ch. [mΩ] Net |m| Role in Benchmark

Conﬁg. A (O-0 Dark)
Conﬁg. B (Radial)
XYZ (Orig. r = 60 mm)
XYZ (Eq. Mass r = 60 mm)
XYZ (Thick rw = 1.18 mm)
XYZ (Eq. Vol. r = 85 mm)
AH-6 Active (m = 0)
AH-2 Axial (m = 0)

8
8
3
3
3
3
6
2

537.9
538.0
346.6
522.9
540.7
532.6
522.2
174.1

1.76a (8.12)
10.03b
Idealizedc
Idealizedc
Idealizedc
Idealizedc
Idealizedc
72.6b

83.72
82.43
258.11
213.28
147.22
217.23
106.49
106.49

≈0
≈0
>0
>0
>0
>0
0
0

Primary coaxial XY array
Radial 8-diagonal variant
Pilot triaxial reference
Fair copper-mass triaxial
Low-RAC equal-mass triaxial
Equal-envelope triaxial
6-ch. zero-dipole baseline
Classical 2-ch. Maxwell pair

a Wire-to-tetrahedral-cell-wall conﬁnement margin (1.76 mm); inter-pyramid wire-to-wire gap is 8.12 mm. b Direct inter-coil wire-

to-wire surface gap. c Idealized equal-radius orthogonal reference coils without radial staggering (centerlines/surfaces overlap at
orthogonal intersections; no mechanical collision penalty applied to baselines).

As veriﬁed in our Block 0 audit, the higher mean RAC of the pilot XYZ baseline (258.11 mΩ) relative to
Conﬁg. A (83.72 mΩ) arises from 1.72× longer wire per channel and tighter turn pitch (2.28 vs. 3.69 mm), which
ampliﬁes proximity loss. Including the equal-copper-mass (522.9 g), thick-wire (540.7 g, RAC = 147.22 mΩ), and
equal-envelope (r = 85 mm, 532.6 g) XYZ variants eliminates resistance-scaling bias.
JL Costumero Burgos · Self-Shielded Stella Octangula Coil Array

Page 3


Preprint Working Paper · Applied Electromagnetics & Multi-Coil Architectures

TC-2026-01 · December 15, 2026

Orthogonal & Isometric Projections — Level 1 Config. A (Coaxial XY Stella Octangula)
A) XY Plan View (+Z toward viewer)
100

B) XZ Elevation (all turns coplanar with XY)

100

Open cavity
r < 35 mm (inradius 40.8 mm)

0

−50

H_tot = 206 mm
(8 pyramids)

50

Z [mm]

Y [mm]

50

4 UP (+Z, CCW)
4 DOWN (-Z, CW)
Dihedral = 70.5288 deg
Cell margin = 1.76 mm
Wire gap = 8.12 mm

0

−50

−100

−100
a = 100.0 mm (unit cell edge)

−100

−50

0
X [mm]

50

−100

100

100

50

50
v_iso [mm]

0

−50

0
X [mm]

50

100

D) 3D Isometric View (Level 1 Config. A, Mode O-0)

100

Central octahedron
dz = 81.6 mm

Z [mm]

C) YZ Elevation (C3v symmetry, no y -> -y mirror)

−50

0

−50

−100

No y -> -y mirror: assembly has C3v symmetry
(120 deg Z rotation + x -> -x mirror).
YZ elevation asymmetry is geometrically exact.

−100

−50

0
Y [mm]

50

100

−100

Sublattice A: 4 UP pyramids (+Z, CCW, copper/orange)
Sublattice B: 4 DOWN pyramids (-Z, CW, blue)
Central octahedral cavity (a = 100 mm)

−100

−50

0
u_iso [mm]

50

100

Figure 1: Orthographic (XY plan, XZ/Y Z elevations) and isometric vector projections of Level 1 Conﬁg. A generated
directly from the SSOT geometry engine (a = 100 mm, octahedral inradius rin = 40.82 mm, exact dihedral 70.5288◦ ). All
18 turns per pyramid are parallel to the XY plane, with 4 UP (+Z, orange/copper) and 4 DOWN (−Z, blue) pyramids
surrounding the open octahedral cavity.

JL Costumero Burgos · Self-Shielded Stella Octangula Coil Array

Page 4


Preprint Working Paper · Applied Electromagnetics & Multi-Coil Architectures

TC-2026-01 · December 15, 2026

Exploded View of Modular Central Cavity Configurations (Modes O-0, O-1, and O-2)

3D Isometric [mm]

Mode O-0: Open Hollow Cavity
(100% free air, cell margin 1.76 mm)

Mode O-2: 8 Nested a/2 Sub-Tetrahedra
(4 UP + 4 DOWN in XY, margin 1.39 mm)

100

100

100

50

50

50

0

0

−50

−50

−50

−100

−100

Open cavity
r < 35 mm

0

−100

XZ Elevation [mm]

Mode O-1: Central Octahedral Coil
(1 horizontal XY coil, margin 10.58 mm)

−50

0

50

−100

100

−100

14 turns | r_w = 0.85 mm | seam return

−50

0

50

100

100

100

50

50

50

0

0

−50

−50

Open cavity
r < 35 mm

0

−50
−100

−100
−100

−50

0
X [mm]

50

−100

14 turns | r_w = 0.85 mm | seam return

−100

100

−50

0
X [mm]

50

8 coils (a/2 = 50 mm) | r_w = 0.58 mm | k_max = 0.0959

−100

100

0

50

100

8 coils (a/2 = 50 mm) | r_w = 0.58 mm | k_max = 0.0959

−100

100

−50

−50

0
X [mm]

50

100

Figure 2: Exploded view of the three central cavity conﬁgurations evaluated on the SSOT Stella Octangula frame: O-0
(open hollow workspace, 100% free air), O-1 (single central octahedral XY coil, wall margin 10.58 mm), and O-2 (eight
nested a/2 sub-tetrahedra for active/passive AC induction, wall margin 1.39 mm).

Architectural Comparison: Config. A (Coaxial XY) vs. Config. B (Radial 8-Diagonal)
Config. B — Radial 8-Diagonal Variant
Turns parallel to the 8 octahedral faces

100

100

50

50
v_iso [mm]

v_iso [mm]

Config. A — Coaxial Vertical XY (+Z / -Z)
All helical turns coplanar with XY

0

−50

−100

0

−50

−100

4 UP (+Z, CCW) + 4 DOWN (-Z, CW)
Cell margin 1.76 mm | Wire gap 8.12 mm

−100

−50

0
u_iso [mm]

50

100

8 radial axes (±1, ±1, ±1)/sqrt(3)
Same 8 cells & Cu mass | Wire gap 10.03 mm

−100

−50

0
u_iso [mm]

50

100

Figure 3: Direct topological comparison between Conﬁg. A (coaxial XY -plane turns, tetrahedral cell-wall margin 1.76 mm,
wire-to-wire gap 8.12 mm) and Conﬁg. B (radial 8-diagonal turns, wire-to-wire gap 10.03 mm) built on identical tetrahedral
envelopes and copper mass (537.9 vs. 538.0 g).

JL Costumero Burgos · Self-Shielded Stella Octangula Coil Array

Page 5


Preprint Working Paper · Applied Electromagnetics & Multi-Coil Architectures

2.3

TC-2026-01 · December 15, 2026

Mandatory Constructive Requirement: Central Coaxial Current Return

Every single-layer helical solenoid carries a net axial drift current +I from its base turn to its apex turn. To satisfy
current continuity (∇ · J = 0) without creating an uncompensated external magnetic dipole loop, each pyramidal
winding must return an unpaired return current −I coaxially along the central symmetry axis of its
own pyramid (via short radial jumpers from apex to axis, straight down the axis to the base plane, and radially
back to the start terminal).
During the independent Block 3 audit (Section 3.3), an alternative routing in which the return conductor runs
straight along an exterior pyramid edge (pend → pstart ) was explicitly simulated. That exterior return generates an
uncompensated transverse dipole moment of 6.06 × 10−3 A · m2 , collapsing the ideal 5R Dark-Mode attenuation of
Conﬁg. A from 42.25 dB (r−5.57 ) down to 29.33 dB (r−3.04 )—a degradation of 12.92 dB that destroys hexadecapolar
conﬁnement. Consequently, central coaxial return routing is a mandatory constructive requirement of
this single-layer architecture, not merely a numerical closure convention. (A simple twisted biﬁlar
wire down the axis carries zero net axial current and cannot cancel a single-layer helix.) An alternative physical
realization using an even-layer counter-wound helix (Layer 1 base→apex, Layer 2 apex→base, exiting at the
base as a twisted pair) also cancels net axial current, but incurs a 5× increase in the Dowell/Ferreira intra-coil
proximity-loss factor (4m2 − 1: 3 → 15 for m = 1 → 2) and elevated inter-layer capacitance and voltage stress.
Even with central coaxial return, two practical details require careful engineering: (i) the radial apex/base jumpers
enclose a small trapezoidal loop per pyramid whose dipole cancels only through global 8-coil symmetry (demanding
repeatable lead dress), and (ii) the coaxial return traverses the full reactive coil voltage (∼ QVdrive ) adjacent to
turn 1 and therefore requires rated dielectric sleeving. By contrast, the auxiliary O-1 coil uses a short exterior
seam return because it is excluded from Dark-Mode far-ﬁeld operation.

3

Electromagnetic Modeling, AC Losses, and Independent Veriﬁcation

3.1

Biot–Savart Field Solver and Regularized Neumann Inductance Matrix

Magnetic ﬂux density B(r) is evaluated analytically over exact piecewise-linear ﬁlament paths using the closedform segment formula of Hanson and Hirshman [12] as implemented in magpylib [25]. Cavity ﬁeld gradients are
quantiﬁed via the Euclidean norm of the gradient of the scalar ﬁeld magnitude,
s
2 
2 
2
∂|B|
∂|B|
∂|B|
∥∇|B|∥2 =
+
+
,
(1)
∂x
∂y
∂z
computed by central ﬁnite diﬀerences on a 25 × 25 × 25 Cartesian grid over [−reval , +reval ]3 (grid spacing ∆ =
2reval /(25 − 1) = 2.92 mm for reval = 35 mm), strictly restricted to grid points at distance dmin ≥ 3.0 mm from
every wire centerline. Focus-to-background contrast is deﬁned as the ratio of spatial-mean AC RMS ﬂux density
inside the open cavity to spherical-mean AC RMS ﬂux density on a 120-point Fibonacci shell at 2R = 0.20 m,
Focus/Bg = ⟨|Brms |⟩r≤reval /⟨|Brms |⟩r=2R, N =120 . Far-ﬁeld conﬁnement at 5R = 0.50 m and 10R is evaluated via
the spherical-mean AC RMS magnitude ⟨|Brms |⟩ over a 60-point Fibonacci sphere (veriﬁed for convergence up to
N = 1000).
Mutual inductances Mij (i ̸= j) are computed via the exact Neumann double line integral discretized by midpoint
Riemann subdivision (nsub = 4 subsegments per p
ﬁlament segment). Self-inductances Li use midpoint subdivision
2 and the exact regularized ﬁnite-length straight(nsub = 6) with regularized oﬀ-diagonal distance |ra − rb |2 + rw
segment self-integral (valid even when subsegment length ℓ ∼ rw ), whose long-wire (ℓ ≫ rw ) asymptote recovers
Rosa’s [30] formula in the high-frequency surface-current limit (Y = 0):
I I
dli · dlj
µ0
Mij =
,
(2)
4π Ci Cj |ri − rj |


 
  

p
ℓ
2ℓ
Y
µ0
ℓ≫rw µ0 ℓ
2 +r
−
−
−
−
→
− ℓ2 + rw
−
1
+
ℓ arsinh
ln
.
Lseg (ℓ, rw ) =
w
2π
rw
2π
rw
4 Y =0
The exact eﬀect of taking Y = 0 rather than ﬁnite-frequency Kelvin internal inductance at 100 kHz is quantiﬁed
in Sections 3.3 and 6.

3.2

AC Winding Resistance and Coupled RLC Circuit Dynamics

Assuming annealed copper at T = 20◦ C (ρCu = 1.678×10−8 Ω·m), the skin depth at f0 = 100 kHz is δ = 0.206 mm
(rw /δ = 4.61 for rw = 0.95 mm). Each coil’s AC resistance RAC (f ) combines the exact Kelvin–Bessel cylindrical
JL Costumero Burgos · Self-Shielded Stella Octangula Coil Array

Page 6


Preprint Working Paper · Applied Electromagnetics & Multi-Coil Architectures

TC-2026-01 · December 15, 2026

skin-eﬀect factor with Ferreira’s [11] additive orthogonality proximity model (generalizing Dowell [8] to round
conductors using real SSOT pitch and inter-coil clearances), yielding RAC,ext = 83.72 mΩ and nominal quality
factor Qext = 41.2.
For AC induction (H3), the coupled N -coil network (N = 16 for Conﬁg. A + O-2, excited by a Vdrive = 12 V
peak source) is solved both in the frequency domain via complex peak-phasor equations Z(ω)I(ω) = V(ω) (timeaveraged power P = 12 Re(V† I)) and in the time domain via adaptive Dormand–Prince RK45 integration of the
coupled state-space RLC ODEs using LU factorization of Lmat . Power transfer eﬃciency is evaluated across passive
loads Rload ∈ {0.10, 0.25, 1.00} Ω, and lumped self-capacitance Cp is estimated via an empirical Medhurst upper
bound multiplied by a conservative 3× proximity factor (cf. analytical cell-based winding-capacitance modeling
in [22]).

3.3

Uniﬁed N = 1000 Monte Carlo Protocol, Phase-Jitter Sweep, and Independent
Audit

To eliminate small-sample quantile variance and establish an actionable controller speciﬁcation, fabrication tolerances are evaluated over a uniﬁed ensemble of N = 1000 Monte Carlo trials with 95% bootstrap conﬁdence intervals
(1000 resamples) applying simultaneous random 3D coil translations (±0.2 mm), 3-axis angular tilts (±0.5◦ ), and
uniform ±2% electrical variations across three regimes:
1. Tight closed-loop current control (baseline Ctrl-I): ±2% amplitude tolerance with residual phase error
∆ϕ = 0.05 (dL dC − 1) ≤ 0.11◦ (≈ 3.1 ns at 100 kHz).
2. Explicit inter-channel phase-jitter sweep: ±2% amplitude error combined with uniform independent
per-channel phase jitter ∆ϕ ∼ U [−∆ϕmax , +∆ϕmax ] for ∆ϕmax ∈ {0.1◦ , 0.5◦ , 1.0◦ , 2.0◦ , 5.0◦ }.
3. Open-loop resonant voltage drive (Open-V ): ±2% L, C, and source-voltage tolerances solved against
the nominal mutual inductance matrix Mnom (held ﬁxed during mechanical perturbations) and renormalized
to P = 0.6697 W.
Every one of the N = 1000 mechanically perturbed conﬁgurations was checked for wire-to-wire collisions via
exact cKDTree surface distance: zero collisions (0/1000) occurred in both Conﬁg. A (minimum wire-to-wire gap
6.96 mm, vs. 8.12 mm static) and Conﬁg. B (7.01 mm, vs. 10.03 mm static).
Prior to manuscript drafting (gate T-030), an independent clean-context auditor veriﬁed our primary physical
claims without importing em_core.py or magpylib, implementing Hanson–Hirshman Biot–Savart and Gauss–
Legendre Neumann quadrature in pure NumPy directly from core/geometry_core.py:
• Far-ﬁeld attenuation at 5R: Independent calculation yielded 42.239 dB (N = 60) and 42.232 dB (N = 1000)
vs. 42.25 dB reported (−0.011 dB, −0.026%).
• Mutual coupling kext–int (N1_DN4↔N1_O2_UP4):
Independent Gauss–Legendre integration gave
M = −0.21204 µH, Lext = 5.510 µH, LO2 = 0.892 µH, and k = 0.09566 (Y = 0) vs. 0.0959 (−0.25%
solver discretization diﬀerence). Including exact Kelvin internal inductance at 100 kHz shifts k to 0.09378 (a
pure internal-inductance shift of −1.97%, or −2.21% total relative to em_core.py Y = 0).
• Deterministic test gates: All ﬁve automated gates—geometry collision/dihedral checks, analytical unit
tests (Biot–Savart triangle 0.00000%, inﬁnite wire 0.00001%, Neumann convergence 0.0196%, unit RLC energy
balance 2.41 × 10−6 ; full 16-coil H3 integral energy balance 5.80 × 10−6 ), live CrossRef veriﬁcation of all 34/34
DOIs and 9 IPC patent documents, SSOT macro consistency, and SHA-256 manifest veriﬁcation—passed at
100%.

4

Results

4.1

H1: Cavity Field Gradient, Focus Contrast, and Fair Baselines

Table 2 summarizes cavity performance across all eleven evaluated operating states (including Conﬁg. B Dipolar-Z
for full parity with Conﬁg. A In-Phase) normalized to P = 0.6697 W inside the open evaluation sphere (r < 35 mm,
100% free air).
Four ﬁndings govern the honest interpretation of H1:
1. Consistent gradient and focus advantage over all fair XYZ baselines (noting channel count):
Conﬁg. A (O-0 Dark, 8 ch.) exceeds the equal-copper-mass
triaxial XYZ baseline (3 ch.) by +59.2% in normal√
ized peak gradient (5.995 vs. 3.766 mT/m/ W) and by +237.6% in focus-to-background contrast (160.4× vs.
47.5×). The gradient advantage holds across every fair XYZ variant (+34.6% vs. original, +39.3% vs. thickwire, +312.3% vs. equal-volume) and across all tested cavity radii (r = 25 mm: +56.5%; r = 45 mm: +799.8%
vs. equal-mass XYZ), comfortably surpassing the +25% H1 threshold.
JL Costumero Burgos · Self-Shielded Stella Octangula Coil Array

Page 7


Preprint Working Paper · Applied Electromagnetics & Multi-Coil Architectures

TC-2026-01 · December 15, 2026

Table 2: Level 1 cavity performance at equal AC coil dissipation (P = 0.6697 W, f0 = 100 kHz, r < 35 mm,
√ 100% unobstructed air). Bold indicates the best value per metric column (maxima for gradient, Focus/Bg, and Bcav / P ; minimum
for CV). The rightmost column reports Conﬁg. A (O-0 Dark) gradient gain relative to each reference baseline.
Conﬁguration

√
√
Ch./Cu [g] ∥∇|B|∥pk√
/ P Focus/Bg Bcav√
/ P
[mT/m/ W]
[×] [µT/ W]

Conﬁg. A (O-0 Dark)
Conﬁg. A (O-0 In-Phase)
Conﬁg. B (Hedgehog)
Conﬁg. B (Alterno)
Conﬁg. B (Dipolar-Z)

8 / 537.9
8 / 537.9
8 / 538.0
8 / 538.0
8 / 538.0

5.995
7.797
6.259
8.615
7.150

160.4
7.5
49.2
53.8
44.0

XYZ (Orig. r = 60 mm)
XYZ (Eq. Mass r = 60 mm)
XYZ (Thick Wire)
XYZ (Eq. Vol. r = 85 mm)
AH-6 Active (m = 0)
AH-2 Axial (m = 0)

3 / 346.6
3 / 522.9
3 / 540.7
3 / 532.6
6 / 522.2
2 / 174.1

4.455
3.766
4.303
1.454
5.326
4.344

53.4
47.5
51.2
18.3
16.4
16.4

72.6
28.7
17.7
59.5
92.8

CV Conﬁg. A Gain
[–]
Over Row
0.34
0.55
0.65
0.53
0.18

Ref. (target)
–
–
–
–

244.1 0.09
359.1 0.06
310.1 0.07
199.1 0.04
96.3 0.34
78.8 0.34

+34.6%
+59.2%
+39.3%
+312.3%
+12.6%
–

2. Honest accounting of Conﬁg. B and AH-6 cavity strengths: Among zero-dipole topologies, Conﬁg.
B
√
(Alterno)
√ achieves the highest peak cavity gradient in the entire benchmark (8.615 mT/m/ W, with
59.5 µT/ W cavity ﬁeld and 10.03 mm wire gap), and Conﬁg. B (Hedgehog) also slightly exceeds Conﬁg. A in
peak gradient (6.259 vs. 5.995). Likewise, the 6-channel
√ AH-6 Active baseline delivers +32.7% higher mean
cavity ﬂux density than Conﬁg. A (96.3 vs. 72.6 µT/ W) at identical uniformity (CV = 0.34), limiting Conﬁg. A’s gradient lead over AH-6 to +12.6%. Conﬁg. A’s distinctive H1 win is spatial focus-to-background
contrast (160.4×, beating
every other topology by ≥ 2.98×, and 3.3× vs. Hedgehog) while preserving a usable
√
cavity ﬁeld (72.6 µT/ W).
3. Internal-ﬁeld physics (Dark Mode vs. In-Phase and preregistered retention): In Conﬁg. A’s coaxial
in-phase state, the axial ﬁelds of the two polar pyramids (+33.7
√ µT) and six equatorial pyramids (−34.1 µT)
nearly cancel at the center (Borigin = 1.08 µT, yielding 23.5 µT/ W at r = 25 mm). Reversing the four DOWN
pyramids into Dark Mode√establishes a polyhedral cusp with a central null (Borigin = 0.58 µT) surrounded by
an active shell of 69.3 µT/ W (CV = 0.22), achieving 253.3% internal ﬁeld retention relative to in-phase (well
above the preregistered ≥ 30%√criterion). By contrast, Conﬁg. B (Hedgehog) retains only 19.1% of Conﬁg. B
(Dipolar-Z) (17.7 vs. 92.8 µT/ W), failing the preregistered < 20% internal-ﬁeld refutation bound.
4. Mandatory caveats (XYZ uniformity and O-1/O-2 proximity exclusion): Triaxial
√ XYZ remains
decisively superior whenever a uniform central magnetic ﬁeld is needed (359.1 vs. √72.6 µT/ W; CV = 0.06
vs. 0.34). Meanwhile, initial raw gradient readings of 689.8 (O-1) and 167.4 mT/m/ W (O-2) were diagnosed
in Block 0 as near-wire 1/r2 proximity artifacts inside
√ occupied cavities: √increasing conductor exclusion to
dmin = 10 mm collapses them to 10.4 and 9.0 mT/m/ W (and 9.48 mT/m/ W inside a clean r ≤ 20 mm inner
sphere for O-1). Accordingly, O-1 and O-2 are strictly excluded from open-cavity H1 comparisons, and we
acknowledge that Conﬁg. A In-Phase yields higher raw gradient (7.797) at the expense of losing Dark-Mode
shielding.

4.2

H2: Far-Field Dark-Mode Conﬁnement, Common-Denominator MC, and Phase
Budget

Under Dark-Mode excitation, Conﬁg. A’s 4 UP / 4 DOWN sublattices cancel the net dipole moment from 0.1819 A·
m2 to a helical residual of 1.049 × 10−4 A · m2 (99.94% suppression). A non-negative least-squares (NNLS) radial
multipole ﬁt (l = 1 . . . 4) to ⟨|Brms (r)|⟩ conﬁrms that at 5R, 93.6% of spherical-mean ﬁeld amplitude (99.5% of
ﬁeld energy ∝ B 2 ) resides in the hexadecapolar l = 4 (r−6 ) term, with numerical SNR = 1012 at 10R. Between 5R
and 10R, the local decay slope transitions smoothly from r−5.95 (4R → 5R) to r−5.33 (7R → 10R, overall mean
r−5.57 ) because the helical residual dipole rises to 35.3% of the far-ﬁeld amplitude at 10R. Figure 4 visualizes
the 3D Biot–Savart streamlines rendered in Blender, while Figure 5 and Table 3 present the uniﬁed N = 1000
common-denominator comparison.
Table 3 reveals three critical engineering conclusions that avoid denominator artifacts:
• Honest common-denominator comparison of Conﬁg. A vs. Conﬁg. B (Hedgehog): Because Conﬁg. B’s tilted radial dipoles produce half the Z-dipolar reference ﬁeld of Conﬁg. A (101.6 vs. 200.8 nT), owndipolar dB metrics cannot be compared directly across topologies. On the common absolute B5R,p95 / AH-6
scale, Conﬁg. B (Hedgehog) is actually 1.15 dB quieter than Conﬁg. A even under N = 1000 Monte
Carlo perturbations (1.911 vs. 2.180 nT; +36.18 vs. +35.04 dB vs. AH-6), and also beats Conﬁg. A ideally
at 5R and 10R (0.0251 vs. 0.0326 nT). Conﬁg. A exhibits a smaller relative MC degradation from its own
JL Costumero Burgos · Self-Shielded Stella Octangula Coil Array

Page 8


Preprint Working Paper · Applied Electromagnetics & Multi-Coil Architectures

TC-2026-01 · December 15, 2026

Figure 4: Three-dimensional Biot–Savart magnetic ﬁeld lines (48 RK4 streamlines from exact analytical ﬁelds) rendered
over the SSOT Blender
geometry of Conﬁg. A in Dark Mode (O-0). Internal cusp ﬂux remains concentrated inside the central
√
cavity (72.6 µT/ W) while external return ﬂux closes tightly around adjacent opposing pyramids, yielding +42.25 dB ideal
attenuation at 5R (r−5.57 ).

Table 3: Far-ﬁeld Dark-Mode conﬁnement (ideal and uniﬁed N = 1000 Monte Carlo with 95% bootstrap CIs under
±0.2 mm, ±0.5◦ , ±2% perturbations) at equal AC coil dissipation (P = 0.6697 W). Cross-architecture MC performance is
compared on the common absolute B5R,p95 [nT] / AH-6 denominator to avoid reference-dipole bias.
Architecture /
Mode

Ideal B5R

Ideal vs.

MC Ctrl-I

[nT] AH-6 [dB] B5R,p95 [nT]
Conﬁg. A (Coaxial
Dark)
Conﬁg. B (Hedgehog)
Conﬁg. B (Alterno)
AH-6 Active (m = 0, 6
ch.)
AH-2 Axial (m = 0, 2
ch.)

MC Ctrl-I vs.

MC Ctrl-I vs.

MC Open-V

AH-6 [dB] (95% CI) Own Dip. [dB] B5R,p95 [nT] (Own)

1.551

+38.00

2.180

+35.04 [34.83, 35.31]

+39.28a

55.10 (+11.23 dB)b

1.200
9.335
123.1

+40.22
+22.41
0.00

1.911 +36.18 [36.01, 36.44]
9.464
+22.29
–
–

+34.51
+20.61
–

53.90 (+5.50 dB)
59.21 (+4.69 dB)
–

100.5

+1.76

–

–

–

–

a Conﬁg. A own-dipolar ideal attenuation is +42.25 dB (5R) and +57.73 dB (10R); MC Ctrl-I 95% CI is [+39.09, +39.55] dB (relative drop 2.96 dB vs. 4.04 dB for Hedgehog from its +38.55 dB ideal). The common AH-6 denominator (123.1 nT) is unperturbed
ideal, making MC-vs.-AH-6 comparisons conservative. b Conﬁg. A Open-V 95% CI is [+11.01, +11.56] dB (deﬁnitively < 12 dB;
+6.99 dB vs. AH-6). At 10R, ideal Hedgehog (0.0251 nT, +49.74 dB vs. AH-6) also beats Conﬁg. A (0.0326 nT, +47.46 dB vs.
AH-6).

JL Costumero Burgos · Self-Shielded Stella Octangula Coil Array

Page 9


Preprint Working Paper · Applied Electromagnetics & Multi-Coil Architectures

TC-2026-01 · December 15, 2026

Level 1 Quantitative Comparison: Config. A (Coaxial XY) vs. Config. B (Radial) and Baselines
H1: Open-Cavity Gradient (r < 35 mm, equal I 2RAC)

H1: Spatial Focus-to-Background Contrast (2R = 0.20 m)

6

6.26

5.99

5.33

4

4.34

3.77

‖∇

|B|‖peak/√ P [mT/m/W1/2]

8.62

8

2
0

40

125
100
53.8x

49.2x

50

47.5x

25

Config. A
Config. B
Config. B
XYZ
AH-6
AH-2
Dark
Hedgehog
Alterno
eq. mass active m=0 axial m=0
(8ch, 538g) (8ch, 538g) (8ch, 538g) (3ch, 523g) (6ch, 522g) (2ch, 174g)

H3: AC Coupling to Nested a/2 Sub-Tetrahedra (O-2)
Config. A (Coaxial XY)
Config. B (Radial)
50.3
47.2

50

36.2

35.0

40
22.4

20

22.3

30
20

10

7.2

7.0

Config. A
Coaxial Dark

16.4x

16.4x

60

Ideal vs. AH-6 (5R)
MC Ctrl-I p05 vs. AH-6 (N=1000)
MC Open-V p05 vs. AH-6 (N=1000)

40.2

75

0

H2: Common-Denominator Far-Field Suppression (N=1000 MC)

38.0

160.4x

150

Config. A
Config. B
Config. B
XYZ
AH-6
AH-2
Dark
Hedgehog
Alterno
eq. mass active m=0 axial m=0
(8ch, 538g) (8ch, 538g) (8ch, 538g) (3ch, 523g) (6ch, 522g) (2ch, 174g)

30

0

175

Metric Value

5R Attenuation vs. Common AH-6 [dB]

50

Focus/Background Contrast ⟨|B|⟩cav/⟨|B|⟩2R

10

Config. B
Hedgehog

6.4

Config. B
Alterno

10
0

9.6

1.0

100 × kext − int

12.3

9.8

9.7
4.0

100 × kext − ext

15.8

2.4

Isolation
ratio

Co-res.
spread [%]

ηco

(0.10 Ω) [%]

Figure 5: Head-to-head Level 1 comparison of Conﬁg. A (coaxial XY ) vs. Conﬁg. B (radial 8-diagonal Hedgehog and
Alterno) and baselines (XYZ equal-mass, AH-6, AH-2) across cavity metrics (H1), uniﬁed N = 1000 common-denominator
far-ﬁeld suppression relative to ideal AH-6 (H2), and AC coupling/isolation to nested a/2 sub-tetrahedra (H3).

JL Costumero Burgos · Self-Shielded Stella Octangula Coil Array

Page 10


Preprint Working Paper · Applied Electromagnetics & Multi-Coil Architectures

TC-2026-01 · December 15, 2026

ideal (2.96 vs. 4.04 dB), but
√ its decisive practical superiority over Hedgehog lies in preserving usable cavity
ﬁeld (72.6 vs. 17.7 µT/ W, 4.1×), passing the preregistered internal-retention criterion (253.3%
vs. Hedgehog’s failing 19.1%), achieving 3.3× sharper focus contrast, and delivering 4.1× better
inter-channel isolation.
• Decisive superiority over unshielded zero-dipole gradiometers (noting channel count): At equal
AC coil dissipation, 8-channel Conﬁg. A outperforms 6-channel active AH-6 by +38.00 dB ideally (+35.04 dB
at MC p05 ) at 5R and +47.46 dB ideally at 10R, and outperforms 2-channel AH-2 by +36.24 dB ideally at 5R,
because quadrupolar anti-Helmholtz ﬁelds decay only as r−4 rather than r−5.57 . (An isotropic equal-current
AH-6 cancels its quadrupole too, but collapses its own cavity ﬁeld by 45.7× relative to active AH-6.)
• Open-loop failure and actionable 100 kHz phase-jitter budget: Under open-loop voltage excitation
with Qext = 41.2 and ±2% L, C tolerances, Conﬁg. A deﬁnitively fails H2 (p05 = +11.23 dB, 95% CI
[+11.01, +11.56] dB < 12 dB, worst-case B5R,p95 = 55.10 nT; Conﬁg. B Hedgehog yields 53.90 nT). Closedloop per-channel current control is therefore mandatory. Crucially, our explicit N = 1000 uniform phase-jitter
sweep at f0 = 100 kHz (coupled with ±2% amplitude and ±0.2 mm/ ± 0.5◦ mechanical tolerances) establishes
a practical hardware speciﬁcation (Table 4): relaxing inter-channel phase error from ±0.1◦ to ±0.5◦ costs only
0.15 dB (B5R,p95 = 2.22 nT); ±1.0◦ retains +38.2 dB (+34.0 dB vs. AH-6); ±2.0◦ retains +35.8 dB (+31.5 dB
vs. AH-6); and even ±5.0◦ (±138.9 ns) still retains +28.8 dB (+24.5 dB vs. AH-6), well above the 12 dB H2
threshold.
Table 4: Actionable f0 = 100 kHz inter-channel uniform phase-jitter budget (∆ϕ ∼ U [−∆ϕmax , +∆ϕmax ], N = 1000 MC
trials with simultaneous ±0.2 mm, ±0.5◦ , and ±2% amplitude error).
Max Phase Jitter ∆ϕmax Timing @ 100 kHz
[ns]
±0.1◦ (tight sync)

±0.5◦ (FPGA/DDS)
±1.0◦ (MCU PWM)
±2.0◦ (relaxed)
±5.0◦ (coarse)

4.3

±2.8
±13.9
±27.8
±55.6
±138.9

Conﬁg. A
B5R,p95
[nT]
2.18
2.22
2.47
3.26
7.30

Conﬁg. A Conﬁg. A vs.
Own
AH-6
p05 [dB]
p05 [dB]
+39.3
+39.1
+38.2
+35.8
+28.8

+35.0
+34.9
+34.0
+31.5
+24.5

Hedgehog
B5R,p95
[nT]

Hedgehog
vs. AH-6
p05 [dB]

1.91
1.95
2.11
2.81
5.96

+36.2
+36.0
+35.3
+32.8
+26.3

H3: Active/Passive AC Induction and Honest Partial Conﬁrmation

Placing the nested a/2 sub-tetrahedra (O-2, nominal LO2 = 0.89 µH) inside Conﬁg. A (nominal Lext = 5.49 µH)
The strongest exterior-to-interior pair
enables active/passive inductive coupling (Figures 6 and 7).
(N1_DN4↔N1_O2_UP4) exhibits kext–int = 0.0959 (slightly below Conﬁg. B’s kext–int = 0.0966, both exceeding 0.05) with highly reproducible active/passive temporal beating under ±2% L, C Monte Carlo perturbations
(median waveform correlation 0.998, 5th-percentile worst case p05 = 0.993). Crucially, Conﬁg. A exhibits 4.1×
lower lateral cross-talk between exterior drive channels than Conﬁg. B (kext–ext = 0.0098 vs. 0.0399), yielding an
inter-channel isolation ratio kext–int /kext–ext = 9.8× vs. 2.4×.
Under co-resonant tuning (Ctune,ext = 461.1 nF, Ctune,O2 = 2860.3 nF, driven at Vdrive = 12 V peak), Conﬁg. A
achieves power transfer eﬃciencies into a passive resistive load on O-2 of 47.2% (Rload = 0.10 Ω), 40.3% (0.25 Ω),
and 22.4% (1.00 Ω). Under uniform-C geometric dual-band tuning (Rload = 0.25 Ω), peak transfer eﬃciency rises
to 64.3% near the upper 248.9 kHz resonance (Figure 7, top panel, top-right subplot) because mutual reactance
ωM increases faster with frequency than RAC (ω). For full transparency, Conﬁg. B outperforms Conﬁg. A
on raw co-resonant WPT eﬃciency at both loads (50.3% at 0.10 Ω and 44.1% at 0.25 Ω) and achieves a
wider 16-coil co-resonant mode spread (15.8% > 15% vs. Conﬁg. A’s 12.3%), driven by Conﬁg. B’s stronger lateral
inter-channel coupling (kext–ext = 0.0399). Empirical lumped Medhurst self-capacitance bounds (Cp,ext ≈ 15 pF,
Cp,O2 ≈ 8 pF) place self-resonant frequencies at 17.5 and 59.8 MHz, implying a negligible shift of 0.0016% (0.0001%
for O-2) at 100 kHz.
Honest reclassiﬁcation of H3 as PARTIALLY CONFIRMED: For Conﬁg. A, the wide 149.3% separation
between 99.6 kHz and 248.9 kHz
p (obtained when all coils share a uniform capacitor C) is strictly geometric,
driven by the inductance ratio Lext /LO2 = 2.49 (a vs. a/2). When exterior and interior windings are co-tuned
to f0 = 100 kHz, pure coupling-induced mode splitting in Conﬁg. A is 9.6% (isolated pair) and 12.3% (full 16-coil
array)—real and physically consistent with k = 0.0959, but below the preregistered 15% splitting threshold
(and resolvable as two distinct Vload peaks only at light damping, Rload = 0.10 Ω). Accordingly, H3 is formally
classiﬁed as PARTIALLY CONFIRMED.

JL Costumero Burgos · Self-Shielded Stella Octangula Coil Array

Page 11


Preprint Working Paper · Applied Electromagnetics & Multi-Coil Architectures

TC-2026-01 · December 15, 2026

Figure 6: Exact 3D Biot–Savart ﬂux linkage (64 RK4 streamlines) between an active exterior pyramid (N1_DN4) and
its nested passive a/2 sub-tetrahedron (N1_O2_UP4), producing kext–int = 0.0959 with 9.8× inter-channel isolation against
neighboring exterior coils.

4.4

Bounded Level 2 (64 + 14) Feasibility Check (Non-Comparative)

To verify whether the coaxial Stella Octangula motif tiles without geometric interference into a 2 × 2 × 2 isotropic
vector matrix (IVM) supercell, a bounded feasibility study was executed on a scaled compact lattice comprising
64 exterior pyramids (32 UP + 32 DOWN, cell edge a2 = 60 mm, 10 turns/pyramid, rw = 0.62 mm, mean RAC =
29.54 mΩ, total copper 0.60 kg, dissipation P = 1.89 W at 1 A, outer radius rmax = 137.7 mm, characteristic
radius R2 = 200 mm) plus 14 horizontal octahedral cavities. We emphasize explicitly that Level 2 results
below constitute an ideal, zero-tolerance internal feasibility self-check against Level 2’s own in-phase
mode—NOT a comparative benchmark against external baselines.
• Collision-free tiling: Deterministic SSOT checks conﬁrm positive cell-wall margins everywhere (1.63 mm for
pyramids, 7.26 mm for octahedral cavities).
• Internal Dark-Mode self-check and residual dipole slope: Ideal alternating UP/DOWN excitation
suppresses the net dipole by 99.93% (from 0.2642 to 1.98 × 10−4 A · m2 ), yielding +59.30 dB at 5R2 = 1.0 m
and +61.85 dB at 10R2 = 2.0 m relative to its own in-phase excitation. The shallower decay exponent r−3.42
between 5R2 and 10R2 arises because at 7.3–14.5 rmax the small uncompensated discrete helical residual
dipole (1.98 × 10−4 A · m2 ) emerges above higher-order multipoles. No Monte Carlo tolerance simulation,
cavity-ﬁeld optimization, or 64-channel phase-synchronization analysis has yet been performed on Level 2.
• Representative coupling hierarchy (all 6 evaluated pairs): Six representative Neumann pairs conﬁrm
clean spatial locality: pyramid↔own-star octahedron k = 0.0720, pyramid↔axial bridge octahedron k =
0.0225, intra-star same-sublattice k = 0.0077, intra-star adjacent UP↔DOWN k = 0.0024, adjacent inter-star
k = 0.0022, and antipodal pair k = 0.00102 (70.6× span across the lattice). Full 78 × 78 mutual-inductance
extraction and quasistatic 3D MI dispersion-band computation [35, 38] are reserved for future work.

5

Discussion and Engineering Trade-oﬀs

The comparative evidence across Tables 2 to 4 clariﬁes the exact design niche of the 8-channel coaxial Stella
Octangula array relative to simpler and radial alternatives:
• Versus Triaxial XYZ
√ (3 channels): Choose XYZ whenever uniform central ﬂux density is the primary goal
(359.1 vs. 72.6 µT/ W, CV = 0.06) and lower driver count (3 vs. 8 channels) is decisive. Choose Conﬁg. A
when a compact workspace requires simultaneous high gradient (+59.2% gain), strong focus-to-background
contrast (+237.6%), and deep far-ﬁeld self-shielding without bulky external cancellation coils.
JL Costumero Burgos · Self-Shielded Stella Octangula Coil Array

Page 12


Preprint Working Paper · Applied Electromagnetics & Multi-Coil Architectures

TC-2026-01 · December 15, 2026

Figure 7: Top (4 subplots): Frequency response |Vload | and power transfer eﬃciency η(ω) of the coupled 16-coil Conﬁg. A
+ O-2 network driven at Vdrive = 12 V peak with Rload = 0.25 Ω, contrasting the uniform-C geometric dual-band regime
(peaks at 99.6 and 248.9 kHz, max eﬃciency 64.3% in the top-right subplot) against co-resonant 100 kHz tuning (40.3%).
Bottom (6 subplots): Time-domain current and load-voltage waveforms under Vdrive = 12 V peak (Rload = 0.25 Ω:
sinusoidal steady-state, ring-down, and sequential switching) conﬁrming stable active-to-passive energy exchange (median
corr = 0.998, p05 = 0.993).

JL Costumero Burgos · Self-Shielded Stella Octangula Coil Array

Page 13


Preprint Working Paper · Applied Electromagnetics & Multi-Coil Architectures

TC-2026-01 · December 15, 2026

• Versus Unshielded Anti-Helmholtz Gradiometers (AH-6, 6 ch.; AH-2, 2 ch.):√AH-6 Active requires
two fewer channels and produces +32.7% higher cavity ﬂux density (96.3 vs. 72.6 µT/ W), while Conﬁg. A
leads by only +12.6% in peak gradient. However, AH-6’s quadrupolar far-ﬁeld decays as r−4 , leaving +38.00 dB
higher ideal stray ﬂux (+35.04 dB under N = 1000 Ctrl-I MC) at 5R than Conﬁg. A.
• Versus Radial Conﬁg. B (8 channels, same copper): Conﬁg. B wins on several concrete metrics: wider
inter-pyramid wire gap (10.03 vs. 8.12 mm; cell wall 1.76 mm), slightly quieter absolute 5R and 10R stray ﬁeld in
Hedgehog mode (both ideal 1.200 vs. 1.551
√ nT and MC 1.911 vs. 2.180 nT, 1.15 dB), higher peak cavity gradient
in Alterno mode (8.615 vs. 5.995 mT/m/ W), slightly higher WPT eﬃciency (50.3% vs. 47.2% at 0.10 Ω; 44.1%
vs. 40.3% at 0.25 Ω), and wider co-resonant spread (15.8% vs. 12.3%). Conversely, Conﬁg. A wins on the
combination required for practical multi-channel cavity instrumentation: 4.1× higher useful cavity
ﬁeld than Hedgehog (passing the ≥ 30% internal-retention criterion that Hedgehog fails at 19.1%), 3.3× sharper
focus-to-background contrast (160.4× vs. 49.2×), smaller relative MC degradation (2.96 vs. 4.04 dB), and 4.1×
better inter-channel isolation (9.8× vs. 2.4×, reducing MIMO cross-coupling kext–ext Q from 1.67 to 0.40).
Regarding realistic TRL 2–3 application domains, our quantitative numbers enforce disciplined scope boundaries.
For biomedical magnetic hyperthermia
[9, 17, 24] requiring 10–30 mT at 100–300 kHz, scaling Conﬁg. A’s air√
core cavity sensitivity (72.6 µT/ W) directly to 10 mT implies ∼ 19.0 kW of continuous copper dissipation—
impractical without ferromagnetic ﬂux concentrators, Litz wire, liquid cooling, or pulsed operation. Conversely,
for low-EMI shielded inductive instrumentation, compact resonant WPT/sensor cavities, active
magnetic gradient chambers, and modular air-core testbeds operating at 0.05–0.5 mT under strict strayﬁeld budgets [13], Conﬁg. A provides a compelling, mechanically open, self-shielded topology—provided both
closed-loop current/phase control and central coaxial return routing are engineered from the outset.

6

Limitations

To ensure transparent interpretation and guide the companion benchtop validation study (Paper 2), six explicit
limitations of the present TRL 2–3 work must be noted:
1. Filamentary Current Model, Y = 0 Self-Inductance, and Solid-Wire Eddy Dipoles: All coils are
discretized as 1D piecewise-linear current ﬁlaments using exact Biot–Savart and regularized Neumann integrals
(Equation (2)) in the high-frequency surface-current limit (Y = 0) [30]. As veriﬁed by our independent audit,
omitting ﬁnite-frequency internal inductance at f0 = 100 kHz shifts kext–int by −1.97% (0.09566 vs. 0.09378 under exact Kelvin internal inductance; −2.21% total relative to em_core.py). Furthermore, Ferreira’s analytical
proximity model [11] captures average conductor losses but omits 3D volumetric eddy-current redistribution in
solid copper wire (rw /δ = 4.61); induced transverse eddy currents on adjacent pyramids can radiate parasitic
diamagnetic dipoles that cap real-world Dark-Mode attenuation below +42.25 dB. Full 3D volumetric FEM
veriﬁcation is recommended prior to high-power prototypes.
2. Omission of Distributed Parasitic Capacitance (Cp ): Although our conservative empirical lumped Medhurst bound (cf. analytical cell-based winding-capacitance modeling in [22]) conﬁrms that self-resonance lies
far above the operating band (17.5 MHz for exterior coils, 59.8 MHz for O-2, shift 0.0016% at 100 kHz), distributed turn-to-turn capacitance, inter-pyramid stray capacitance across close faces under high reactive coil
voltages (QVdrive ), and bobbin dielectric losses are excluded from the state-space circuit model. Unbalanced
displacement currents between UP and DOWN sublattices could limit far-ﬁeld cancellation at higher voltages
or multi-megahertz operation (≳ 5 MHz).
3. Tight Mechanical Clearances (1.39–1.76 mm Cell Margins) and Return Routing Sensitivity: Although Conﬁg. A’s direct inter-pyramid wire-to-wire gap is 8.12 mm (staying ≥ 6.96 mm with 0/1000 collisions
across all MC trials), its wire-to-tetrahedral-cell-wall conﬁnement margin is only 1.76 mm (dropping to 1.39 mm
in nested O-2 and 1.63 mm in Level 2), compared with Conﬁg. B’s 10.03 mm wire gap. Fabricating Conﬁg. A
demands rigid CNC/SLA coil formers, rated enamel/Kapton insulation (especially between the central coaxial
return and turn 1), and repeatable base jumper dress. As demonstrated in Section 2.3, abandoning central
coaxial return degrades ideal 5R attenuation from 42.25 to 29.33 dB.
4. MIMO Resonant Control Coupling, Driver Overhead, and Thermal Scaling: Even Conﬁg. A’s low
lateral coupling (kext–ext = 0.0098) multiplied by Qext = 41.2 yields a normalized oﬀ-diagonal mutual reactance
|Zij |/RAC = kext–ext Qext = 0.40 (corresponding to a reﬂected resistance contribution ∝ (kQ)2 ≈ 16% of RAC ,
rising to kQ = 1.67 in Conﬁg. B). Thus the 8 phase-regulated current loops form a coupled MIMO resonant
plant rather than 8 independent SISO loops, and the switching/conduction overhead of 8 synchronized 100 kHz
inverters is not included in the coil-only P = 0.6697 W normalization. (Open-V MC also held Mnom ﬁxed
during mechanical perturbations.) Moreover, solid wire at rw /δ = 4.61 incurs steep thermal scaling: reaching
JL Costumero Burgos · Self-Shielded Stella Octangula Coil Array

Page 14


Preprint Working Paper · Applied Electromagnetics & Multi-Coil Architectures

TC-2026-01 · December 15, 2026

2

1 mT continuous cavity ﬂux density requires P ≈ 190 W (23.7 W/pyramid, I ≈ 16.8 A RMS, J ≈ 5.9 A/mm ),
where copper heating (αCu ≈ 0.39%/K) and thermal L, C drift are unmodeled. Switching to Litz wire lowers
RAC but raises Q, increasing open-loop detuning sensitivity further.
5. Baseline Coverage, Uniform-Field Trade-oﬀ, and Level 2 Scope: Triaxial XYZ
cages remain strictly
√
superior whenever uniform central ﬁeld amplitude is prioritized (359.1 vs. 72.6 µT/ W), and our zero-dipole
baselines (AH-6, AH-2) are unshielded quadrupolar coils rather than actively-shielded coaxial multi-coil cages
(which also achieve l ≥ 3–4 external suppression in MRI/magnetometry). Moreover, the 64-pyramid Level 2
analysis (Section 4.4) is strictly an ideal, zero-tolerance geometric and internal Dark-Mode feasibility check
(with residual helical dipole decay r−3.42 ), without Monte Carlo tolerance analysis, cavity-ﬁeld characterization,
64-channel thermal/phase-sync budgets, or full 3D MI dispersion calculation.
6. Absence of Experimental Benchtop Validation: Every result reported here is theoretical and numerical.
No physical prototype has yet been wound or measured. Experimental veriﬁcation of S-parameters, RAC (f ),
resonant Q, 8-channel MIMO current/phase-controller stability, thermal rise, and 3-axis Hall/ﬂuxgate far-ﬁeld
cancellation maps is deferred to a dedicated experimental companion paper (Paper 2).

7

Conclusions and Reproducibility

We have presented a preregistered, independently veriﬁed quantitative study of an eight-coil coaxial Stella Octangula air-core array at f0 = 100 kHz. Table 5 consolidates the ﬁnal preregistered hypothesis verdicts without
altering any initial threshold.
Table 5: Summary of preregistered hypothesis verdicts after adversarial audit (Block 0), independent zero-shared-code
veriﬁcation (T-030), and uniﬁed N = 1000 Monte Carlo testing.
Hyp. Final Verdict
H1

H2

H3

Quantitative Evidence and Mandatory Conditions

Conﬁrmed (with caveats)

Conﬁg. A (8 ch., O-0 Dark) beats all fair XYZ baselines (3 ch.) in gradient (+59.2% eq.
mass) and focus contrast (+237.6%). Caveats: √
O-1/O-2 excluded (near-wire proximity);
XYZ wins in uniform ﬁeld (359.1 vs. 72.6 µT/ W); Conﬁg. B Alterno achieves higher
gradient (8.615) and AH-6 Active higher cavity B (96.3).
Conﬁrmed (ctrl-I/ϕ + coax. req.) Ideal attenuation +42.25 dB (5R, r−5.57 ), +38.00 dB vs. AH-6 (6 ch.), internal retention 253.3% (Hedgehog fails at 19.1%). Uniﬁed N = 1000 Ctrl-I MC achieves
B5R,p95 = 2.180 nT (+35.04 dB vs. AH-6; +39.28 dB vs. own; ±2◦ phase jitter still
retains +35.8 dB). Open-loop voltage drive FAILS H2 (+11.23 dB < 12 dB). Central coaxial return is mandatory (42.25 → 29.33 dB without it).
Partially Conﬁrmed
Strong kext–int = 0.0959, 9.8× inter-channel isolation, reproducible beating (p05 =
0.993), and 47.2% WPT eﬃciency. However, pure co-resonant mode splitting in Conﬁg. A (9.6%–12.3%) is < 15%; the 149.3% dual-band is geometric (a vs. a/2).

All reported simulation, geometric, and audit metrics in this manuscript are injected algorithmically from a
single JSON source of truth via deterministic LaTeX macros, backed by 34 live CrossRef-veriﬁed references, 9
real-assignee IPC prior-art patent documents (8 granted patents and 1 published application), deterministic unit
tests, and a SHA-256 cryptographic manifest covering all scripts, data tables, and ﬁgures.

Declarations
Funding: This independent research received no external commercial or institutional funding.
Competing Interests and Intellectual Property: The author declares no competing ﬁnancial interests. This
theoretical and numerical study (Document 1) is released as an open-access defensive publication; no patent or
utility model is sought on the architecture analyzed herein. Physical prototyping and any benchtop implementation
details remain deferred to a separate companion study (Document 2).
Data and Code Availability: All SSOT Python scripts, Blender CAD generation routines, JSON/CSV datasets,
veriﬁcation tests, and SHA-256 manifests are packaged for open archival under MIT (code), CC-BY-4.0 (manuscript
and ﬁgures), and CC0-1.0 (reproducible datasets) licenses (strictly excluding third-party copyrighted PDFs).

References
[1] C.P. Baliarda, C.B. Borau, M.N. Rodero, and J.R. Robert. An iterative model for fractal antennas: application
to the Sierpinski gasket antenna. IEEE Transactions on Antennas and Propagation, 48(5):713–719, 2000. doi:
10.1109/8.855489.
JL Costumero Burgos · Self-Shielded Stella Octangula Coil Array

Page 15


Preprint Working Paper · Applied Electromagnetics & Multi-Coil Architectures

TC-2026-01 · December 15, 2026

[2] David Francis Berdy. Superposed structure 3D orthogonal through substrate inductor. Patent US9275786B2
(Assignee: Qualcomm Inc; IPC: H01F17/00, H01F17/0006, H01F17/0013), 2016. URL https://patents.go
ogle.com/patent/US9275786B2/en.
[3] Robert W. Bussard. Method and apparatus for controlling charged particles. Patent US4826646A (Assignee:
Energy Matter Conversion Corp Inc; IPC: H05H1/00, H05H1/02, H05H1/03), 1989. URL https://patent
s.google.com/patent/US4826646A/en.
[4] Robert W. Bussard. Some physics considerations of magnetic inertial-electrostatic conﬁnement: A new concept
for spherical converging-ﬂow fusion. Fusion Technology, 19(2):273–293, 1991. doi: 10.13182/fst91-a29364.
[5] Xiaojie Dang, Prasad Jayathurathnage, Fu Liu, Shamsul Arefeen Al Mahmud, Constantin R. Simovski, and
Sergei A. Tretyakov. High-eﬃciency omnidirectional wireless power transfer system. IEEE Journal of Emerging and Selected Topics in Industrial Electronics, 3(3):403–410, 2022. doi: 10.1109/jestie.2022.3155365.
[6] V.S. Deshpande, N.A. Fleck, and M.F. Ashby. Eﬀective properties of the octet-truss lattice material. Journal
of the Mechanics and Physics of Solids, 49(8):1747–1769, 2001. doi: 10.1016/s0022-5096(01)00010-2.
[7] Snezana M. Djuric and Georges Dubourg. Fractal inductors on ﬂexible plastic substrate fabricated by laser
ablation. Microelectronic Engineering, 168:10–14, 2017. doi: 10.1016/j.mee.2016.10.008.
[8] P.L. Dowell. Eﬀects of eddy currents in transformer windings. Proceedings of the Institution of Electrical
Engineers, 113(8):1387–1394, 1966. doi: 10.1049/piee.1966.0236.
[9] Silvio Dutz and Rudolf Hergt. Magnetic particle hyperthermia—a promising tumour therapy? Nanotechnology, 25(45):452001, 2014. doi: 10.1088/0957-4484/25/45/452001.
[10] Mostafa S.A. Elsayed and Damiano Pasini. Multiscale structural design of columns made of regular octet-truss
lattice material. International Journal of Solids and Structures, 47(14-15):1764–1774, 2010. doi: 10.1016/j.ij
solstr.2010.03.003.
[11] J.A. Ferreira. Improved analytical modeling of conductive losses in magnetic components. IEEE Transactions
on Power Electronics, 9(1):127–131, 1994. doi: 10.1109/63.285503.
[12] James D. Hanson and Steven P. Hirshman. Compact expressions for the Biot–Savart ﬁelds of a ﬁlamentary
segment. Physics of Plasmas, 9(10):4410–4412, 2002. doi: 10.1063/1.1507589.
[13] International Commission on Non-Ionizing Radiation Protection (ICNIRP). Guidelines for limiting exposure
to time-varying electric and magnetic ﬁelds (1 Hz to 100 kHz). Health Physics, 99(6):818–836, 2010. doi:
10.1097/hp.0b013e3181f06c86.
[14] Hiroki Ishikawa and Yoshihiko Kuwahara. Evaluation of a fractal loop for wireless power transmission. In
2016 IEEE Wireless Power Transfer Conference (WPTC), pages 1–3, 2016. doi: 10.1109/wpt.2016.7498810.
[15] Prasad Jayathurathnage, Xiaojie Dang, Constantin Simovski, and Sergei Tretyakov. Self-tuning omnidirectional wireless power transfer using double-toroidal helix coils. IEEE Transactions on Industrial Electronics,
69(7):6828–6837, 2022. doi: 10.1109/tie.2021.3097663.
[16] Uei-Ming Jow and Maysam Ghovanloo. Geometrical design of a scalable overlapping planar spiral coil array
to generate a homogeneous magnetic ﬁeld. IEEE Transactions on Magnetics, 49(6):2933–2945, 2013. doi:
10.1109/tmag.2012.2235181.
[17] Challa S.S.R. Kumar and Faruq Mohammad. Magnetic nanomaterials for hyperthermia-based therapy and
controlled drug delivery. Advanced Drug Delivery Reviews, 63(9):789–808, 2011. doi: 10.1016/j.addr.2011.03
.008.
[18] Michael P. Kummer, Jake J. Abbott, Bradley E. Kratochvil, Ruedi Borer, Ali Sengul, and Bradley J. Nelson.
OctoMag: An electromagnetic system for 5-DOF wireless micromanipulation. IEEE Transactions on Robotics,
26(6):1006–1017, 2010. doi: 10.1109/tro.2010.2073030.
[19] André Kurs, Aristeidis Karalis, Robert Moﬀatt, J. D. Joannopoulos, Peter Fisher, and Marin Soljačić. Wireless
power transfer via strongly coupled magnetic resonances. Science, 317(5834):83–86, 2007. doi: 10.1126/scie
nce.1143254.
[20] Nathan Lazarus, Christopher D. Meyer, and Sarah S. Bedair. Fractal inductors. IEEE Transactions on
Magnetics, 50(4):1–8, 2014. doi: 10.1109/tmag.2013.2290510.

JL Costumero Burgos · Self-Shielded Stella Octangula Coil Array

Page 16


Preprint Working Paper · Applied Electromagnetics & Multi-Coil Architectures

TC-2026-01 · December 15, 2026

[21] G. Patrick Martin. Tetrahedral array for constant gain hemispherical coverage. Patent US11764469B2 (Assignee: Specialized Arrays Inc; IPC: G01S13/00, G01S13/02, G01S13/06), 2023. URL https://patents.go
ogle.com/patent/US11764469B2/en.
[22] A. Massarini and M.K. Kazimierczuk. Self-capacitance of inductors. IEEE Transactions on Power Electronics,
12(4):671–676, 1997. doi: 10.1109/63.602562.
[23] Gabriel Isaac Mayo. Wireless power orthogonal polarization antenna array. Patent US9153998B2 (Assignee:
Qualcomm Inc; IPC: H02J5/005, H02J50/00, H02J50/10), 2015. URL https://patents.google.com/pat
ent/US9153998B2/en.
[24] Boubker Mehdaoui, Anca Meﬀre, Julian Carrey, Sébastien Lachaize, Lise-Marie Lacroix, Michel Gougeon,
Bruno Chaudret, and Marc Respaud. Optimal size of nanoparticles for magnetic hyperthermia: A combined
theoretical and experimental study. Advanced Functional Materials, 21(23):4573–4581, 2011. doi: 10.1002/
adfm.201101243.
[25] Michael Ortner and Lucas Gabriel Coliado Bandeira. Magpylib: A free python package for magnetic ﬁeld
computation. SoftwareX, 11:100466, 2020. doi: 10.1016/j.softx.2020.100466.
[26] Changbyung Park, Sungwoo Lee, Gyu-Hyeong Cho, Su-Yong Choi, and Chun T. Rim. Two-dimensional
inductive power transfer system for mobile robots using evenly displaced multiple pickups. IEEE Transactions
on Industry Applications, 50(1):558–565, 2014. doi: 10.1109/tia.2013.2271604.
[27] Jaeyoung Park, Nicholas A. Krall, Giovanni Lapenta, and Masayuki Ono. Polywell revisited. Journal of
Fusion Energy, 45(1):25, 2026. doi: 10.1007/s10894-026-00566-y.
[28] Francis Eugene Parsche. Polyhedral antenna and associated methods. Patent US7808441B2 (Assignee: Harris
Corp; IPC: H01Q7/00), 2010. URL https://patents.google.com/patent/US7808441B2/en.
[29] Armando Ramos-Sebastian and Sung Hoon Kim. Magnetic force-propelled 3D locomotion control for magnetic
microrobots via simple modiﬁed three-axis Helmholtz coil system. IEEE Access, 9:128755–128764, 2021. doi:
10.1109/access.2021.3113765.
[30] E. B. Rosa. The self and mutual-inductances of linear conductors. Bulletin of the Bureau of Standards, 4(2):
301–344, 1908. doi: 10.6028/bulletin.088.
[31] Francis J. Russo. Multi-coil electromagnetic apparatus. Patent US11338150B2 (Assignee: AAH Holdings
LLC; IPC: A61B18/00, A61B18/18, A61N1/00), 2022. URL https://patents.google.com/patent/US11
338150B2/en.
[32] J.F. Santarius and K.H. Simmons. Performance of Polywell inertial-electrostatic conﬁnement for applications.
In International Conference on Plasma Science, page 258, 1995. doi: 10.1109/plasma.1995.533472.
[33] E. Shamonina. Magnetoinductive polaritons: Hybrid modes of metamaterials with interelement coupling.
Physical Review B, 85(15):155146, 2012. doi: 10.1103/physrevb.85.155146.
[34] E Shamonina and L Solymar. Magneto-inductive waves supported by metamaterial elements: components
for a one-dimensional waveguide. Journal of Physics D: Applied Physics, 37(3):362–367, 2004. doi: 10.1088/
0022-3727/37/3/008.
[35] E. Shamonina, V. A. Kalinin, K. H. Ringhofer, and L. Solymar. Magnetoinductive waves in one, two, and
three dimensions. Journal of Applied Physics, 92(10):6252–6261, 2002. doi: 10.1063/1.1510945.
[36] E. Shamonina, V.A. Kalinin, K.H. Ringhofer, and L. Solymar. Magneto-inductive waveguide. Electronics
Letters, 38(8):371–373, 2002. doi: 10.1049/el:20020258.
[37] Jakub Sikorski, Alper Denasi, Giuseppe Bucchi, Stefano Scheggi, and Sarthak Misra. Vision-based 3-D control
of magnetically actuated catheter using BigMag—an array of mobile electromagnetic coils. IEEE/ASME
Transactions on Mechatronics, 24(2):505–516, 2019. doi: 10.1109/tmech.2019.2893166.
[38] L Solymar and E Shamonina. Waves in Metamaterials. Oxford University Press, 2009. doi: 10.1093/oso/97
80199215331.001.0001.
[39] Srikanthan Sridharan. Inductor structure with multiple windings with uncoupled magnetic ﬁelds. U.S. Patent
Application US20210090789A1 (Assignee: Ford Global Technologies LLC; IPC: H01F27/00, H01F27/24,
H01F27/255), 2021. URL https://patents.google.com/patent/US20210090789A1/en.

JL Costumero Burgos · Self-Shielded Stella Octangula Coil Array

Page 17


Preprint Working Paper · Applied Electromagnetics & Multi-Coil Architectures

TC-2026-01 · December 15, 2026

[40] R.R.A. Syms, E. Shamonina, and L. Solymar. Magneto-inductive waveguide devices. IEE Proceedings Microwaves, Antennas and Propagation, 153(2):111–121, 2006. doi: 10.1049/ip-map:20050119.
[41] Gerard Cornelis van Rhoon.
Hyperthermia system and a method for generating a focused threedimensional RF ﬁeld. Patent US10967195B2 (Assignee: Erasmus MC; IPC: A61B17/00, A61B2017/00017,
A61B2017/00022), 2021. URL https://patents.google.com/patent/US10967195B2/en.
[42] Joshua Aaron Yankowitz. Wireless charging platforms via three-dimensional phased coil arrays. Patent
EP3347968B1 (Assignee: Yank Technologies Inc; IPC: H01F38/00, H01F38/14, H02J50/00), 2021. URL
https://patents.google.com/patent/EP3347968B1/en.
[43] Yuhu Zhao, Zhengfeng Ming, and Binbin Han. Analytical modelling of high-frequency losses in toroidal
inductors. IET Power Electronics, 16(9):1538–1547, 2023. doi: 10.1049/pel2.12493.

JL Costumero Burgos · Self-Shielded Stella Octangula Coil Array

Page 18

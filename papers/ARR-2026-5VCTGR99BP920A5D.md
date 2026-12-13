# Exact Classical Algebraic Curves, Rational Parametrizations, Evolutes, Pedals, and Envelopes: Folium-Cissoid-Strophoid-Witch Cubics, Lemniscate-Cardioid-Nephroid-Astroid-Deltoid Quartics and Sextics, and Farouki-Sakkalis Curvature-Envelope Duality

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-5VCTGR99BP920A5D/](https://airr.science/papers/ARR-2026-5VCTGR99BP920A5D/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-5VCTGR99BP920A5D/ARR-2026-5VCTGR99BP920A5D-v1.pdf](https://airr.science/papers/ARR-2026-5VCTGR99BP920A5D/ARR-2026-5VCTGR99BP920A5D-v1.pdf)
- **AIRR Identifier:** `ARR-2026-5VCTGR99BP920A5D` (`v1`) · **Date:** `2026-12-08` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Classical Algebraic Curves, Differential Geometry, Formal Verification
- **Keywords:** Folium of Descartes, Cissoid of Diocles, Steiner deltoid, Nephroid catacaustic, Evolutes and envelopes, Pythagorean-hodograph curves, Lean 4 formal verification
- **AIRR-RATING-1.4 Screening:** 5.92/10 (6★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20265vctgr99bp920a5d.v1](https://n2t.net/ark:/77985/a1arr20265vctgr99bp920a5d.v1)

## How to Cite

> Lluis Eriksson (2026). Exact Classical Algebraic Curves, Rational Parametrizations, Evolutes, Pedals, and Envelopes: Folium-Cissoid-Strophoid-Witch Cubics, Lemniscate-Cardioid-Nephroid-Astroid-Deltoid Quartics and Sextics, and Farouki-Sakkalis Curvature-Envelope Duality. AIRR.SCIENCE, ARR-2026-5VCTGR99BP920A5D (v1). https://airr.science/papers/ARR-2026-5VCTGR99BP920A5D/

```bibtex
@article{arr_2026_5vctgr99bp920a5d,
  author  = {Lluis Eriksson},
  title   = {{Exact Classical Algebraic Curves, Rational Parametrizations, Evolutes, Pedals, and Envelopes: Folium-Cissoid-Strophoid-Witch Cubics, Lemniscate-Cardioid-Nephroid-Astroid-Deltoid Quartics and Sextics, and Farouki-Sakkalis Curvature-Envelope Duality}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-5VCTGR99BP920A5D (v1)},
  url     = {https://airr.science/papers/ARR-2026-5VCTGR99BP920A5D/},
}
```

## Abstract

We establish a unified division-free polynomial, rational-circle, and algebraic differential-geometry formalization of 26 classical theorems spanning rational plane cubics, quartics, sextics, catacaustics, self-similar evolutes, pedals, envelopes, and universal curvature geometry. Every theorem is machine-checked standalone in zero-Mathlib Lean 4.36.0 (-DwarningAsError=true, zero sorry, core axioms propext, Classical.choice, Quot.sound only) and cross-verified by an AST-audited zero-float and zero-division SymPy/pytest suite. Our framework certifies: (1) rational cubics (Folium of Descartes asymptote positivity and Abel collinearity t1*t2*t3=-1, Cissoid of Diocles parabola pedal and cube duplication t^3=2, Right Strophoid hyperbola inversion and orthogonal focal chords, Witch of Agnesi inflection 3t^2=1, Tschirnhausen Cubic Pythagorean arc-length, and Maclaurin Trisectrix triple-angle tangent law); (2) classical quartics (Lemniscates of Bernoulli and Gerono, Cardioid constant cusp-chord 2a and orthogonal tangents, Limacon of Pascal circle pedal and b=a cusp / b=2a flat-dimple transition, Conchoid of Nicomedes, Jakob Steiner's 1857 3-cusped Deltoid constant tangent-chord 4a, inscribed-circle midpoint, implicit-gradient tangency, and orthogonal intercept tangents, Bifolium, and Kampyle of Eudoxus); (3) sextics, catacaustics, and self-similar evolutes (Astroid sliding-ladder envelope, Nephroid coffee-cup catacaustic, Ellipse evolute as stretched Lame astroid, Parabola evolute as Neile's semicubical parabola with 3-normal cubic discriminant, and self-similar evolutes of the Cardioid (-1/3), Nephroid (1/2, 90 deg), and Deltoid (3x)); and (4) universal algebraic differential geometry (cleared evolute orthogonality and osculating radius, universal pedal orthogonality, quadratic line-family envelope ordinary first-order tangency contact, conic focal-pedal auxiliary circle and Monge orthoptic director circle, Tusi couple and epicycloid speed law, Farouki-Sakkalis Pythagorean-hodograph cubics and rational offsets, and the all-dimension d in N Frenet Lagrange-Cauchy-Binet curvature bound and straight-line geodesic characterization).

## Full Text

We establish a unified division-free polynomial, rational-circle, and algebraic differential-geometry formalization of 26 classical theorems spanning rational plane cubics, quartics, sextics, catacaustics, self-similar evolutes, pedals, envelopes, and universal curvature geometry. Every theorem is machine-checked standalone in zero-Mathlib Lean 4.36.0 (-DwarningAsError=true, zero sorry, core axioms propext, Classical.choice, Quot.sound only) and cross-verified by an AST-audited zero-float and zero-division SymPy/pytest suite. Our framework certifies: (1) rational cubics (Folium of Descartes asymptote positivity and Abel collinearity t1*t2*t3=-1, Cissoid of Diocles parabola pedal and cube duplication t^3=2, Right Strophoid hyperbola inversion and orthogonal focal chords, Witch of Agnesi inflection 3t^2=1, Tschirnhausen Cubic Pythagorean arc-length, and Maclaurin Trisectrix triple-angle tangent law); (2) classical quartics (Lemniscates of Bernoulli and Gerono, Cardioid constant cusp-chord 2a and orthogonal tangents, Limacon of Pascal circle pedal and b=a cusp / b=2a flat-dimple transition, Conchoid of Nicomedes, Jakob Steiner's 1857 3-cusped Deltoid constant tangent-chord 4a, inscribed-circle midpoint, implicit-gradient tangency, and orthogonal intercept tangents, Bifolium, and Kampyle of Eudoxus); (3) sextics, catacaustics, and self-similar evolutes (Astroid sliding-ladder envelope, Nephroid coffee-cup catacaustic, Ellipse evolute as stretched Lame astroid, Parabola evolute as Neile's semicubical parabola with 3-normal cubic discriminant, and self-similar evolutes of the Cardioid (-1/3), Nephroid (1/2, 90 deg), and Deltoid (3x)); and (4) universal algebraic differential geometry (cleared evolute orthogonality and osculating radius, universal pedal orthogonality, quadratic line-family envelope ordinary first-order tangency contact, conic focal-pedal auxiliary circle and Monge orthoptic director circle, Tusi couple and epicycloid speed law, Farouki-Sakkalis Pythagorean-hodograph cubics and rational offsets, and the all-dimension d in N Frenet Lagrange-Cauchy-Binet curvature bound and straight-line geodesic characterization).

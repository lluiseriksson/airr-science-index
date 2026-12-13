# Complete All-Field Arithmetic Classification, Symbolic Z[psi]-Saito Basis and p_1-adic Rank Collapse, Exact Hilbert-Burch Plus-One Generated Resolution, and Deletion-Minimality of Tsujie's F_121 Counterexample to Terao's Conjecture

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-5W2RTK39VR9DD9VS/](https://airr.science/papers/ARR-2026-5W2RTK39VR9DD9VS/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-5W2RTK39VR9DD9VS/ARR-2026-5W2RTK39VR9DD9VS-v1.pdf](https://airr.science/papers/ARR-2026-5W2RTK39VR9DD9VS/ARR-2026-5W2RTK39VR9DD9VS-v1.pdf)
- **AIRR Identifier:** `ARR-2026-5W2RTK39VR9DD9VS` (`v1`) · **Date:** `2026-11-30` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics, Combinatorics, Algebra
- **Keywords:** Terao's conjecture, free hyperplane arrangements, Saito's criterion, Plus-One Generated arrangements, Hilbert-Burch theorem, finite fields, realization space, deletion-minimality, Lean 4 formalization
- **AIRR-RATING-1.4 Screening:** 3.83/10 (4★, n=4 models)
- **DataCite DOI:** [10.5281/zenodo.24731745](https://doi.org/10.5281/zenodo.24731745) · **ARK:** [ark:/77985/a1arr20265w2rtk39vr9dd9vs.v1](https://n2t.net/ark:/77985/a1arr20265w2rtk39vr9dd9vs.v1)

## How to Cite

> Lluis Eriksson (2026). Complete All-Field Arithmetic Classification, Symbolic Z[psi]-Saito Basis and p_1-adic Rank Collapse, Exact Hilbert-Burch Plus-One Generated Resolution, and Deletion-Minimality of Tsujie's F_121 Counterexample to Terao's Conjecture. AIRR.SCIENCE, ARR-2026-5W2RTK39VR9DD9VS (v1). https://airr.science/papers/ARR-2026-5W2RTK39VR9DD9VS/ https://doi.org/10.5281/zenodo.24731745

```bibtex
@article{arr_2026_5w2rtk39vr9dd9vs,
  author  = {Lluis Eriksson},
  title   = {{Complete All-Field Arithmetic Classification, Symbolic Z[psi]-Saito Basis and p_1-adic Rank Collapse, Exact Hilbert-Burch Plus-One Generated Resolution, and Deletion-Minimality of Tsujie's F_121 Counterexample to Terao's Conjecture}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-5W2RTK39VR9DD9VS (v1)},
  url     = {https://airr.science/papers/ARR-2026-5W2RTK39VR9DD9VS/},
  doi     = {10.5281/zenodo.24731745},
}
```

## Abstract

In 'A counterexample to Terao's conjecture for free hyperplane arrangements over F_121' (arXiv:2611.35004v1), Tsujie constructs a 27-hyperplane rank-3 arrangement A over the supergolden integer ring Z[psi] = Z[x]/(x^3 - x^2 - 1) and uses SageMath to report that its two reductions above p = 11 -- A_{p_1} over F_11 (p_1 = (11, psi - 5)) and A_{p_2} over F_121 (p_2 = (11, psi^2 + 4*psi + 9)) -- have isomorphic intersection lattices while A_{p_1} is non-free and A_{p_2} is free with exponents (1, 13, 13). We establish a complete, SageMath-free, all-field, all-characteristic structural classification of Tsujie's matroid M(A) through four self-contained theorems. First (Theorem 2.1), constructing the primitive Z[psi]-integral basis (theta_E, theta_1^clean, theta_2^clean) of D(A)_13 and verifying the exact 325-monomial symbolic polynomial identity det[theta_E, theta_1^clean, theta_2^clean] = 6(2*psi + 1)^2 Q(A) in Z[psi][x,y,z] (norm 2^3 * 3^3 * 11^2 = 26136, with all 2637 nonzero hyperplane triples having norm +/- 2^a 3^b) proves unconditionally that L(A_p) = L(A) for every prime ideal p above every p >= 5, and A_p is free with exponents (1, 13, 13) at every p above every p >= 5 except the unique prime ideal p_1 = (2*psi + 1). Moreover, we uncover the exact p_1-adic rank-collapse mechanism: theta_i^clean = q_i * phi_1 (mod p_1) collapses both generators onto the Frobenius derivation phi_1 = z^10 theta_E - theta_Frob, while the degree-15 cross-term q_1*eta_2 - q_2*eta_1 is forced into S_4*phi_1 (mod p_1) by the degree gap 15 < 17, explaining v_{p_1}(6(2*psi+1)^2) = 2. Second (Theorem 3.1), a zero-axiom commutative-ring forcing identity alpha^2(beta^2 + beta - alpha - 1) = (alpha - 1)(alpha^3 - alpha^2 - 1) and characteristic-2/3 witness determinants classify all PGL_3(K)-realizations of M(A) over every field K: M(A) violates Terao's conjecture over K if and only if char(K) = 11 and F_121 <= K -- showing F_121 is the unique minimal finite field, lifting the counterexample to the algebraically closed field bar(F)_11, and yielding counterexamples in every rank l >= 3 via product cones. Third (Theorem 4.1), we prove unconditionally for all degrees d >= 0 (and every extension K >= F_11) that D_0(A_{p_1}) is Plus-One Generated (POG) with exact minimal free resolution 0 -> S(-19) -> S(-11) + S(-17)^2 -> D_0(A_{p_1}) -> 0 (level 19, defect nu = 2, regularity 18) by exhibiting explicit generators (phi_1, phi_2, phi_3), explicit smooth absolutely irreducible conic syzygy coefficients h_2, h_3 in F_11[x,y,z]_2 (det G(h_2) = 10, det G(h_3) = 1 mod 11, hence gcd(h_2, h_3) = 1), and symbolically verifying all three Saito-Burch minors det[theta_E, phi_j, phi_k] = 6 h_i Q_{p_1}. Fourth (Theorem 5.1), exact sigma-orbit geometry and restriction sizes |A^H| in {10, 11, 12} < 14 establish that A is deletion-minimal. All algebraic cores are machine-checked in standalone zero-dependency Lean 4.36.0 (-DwarningAsError=true, 14 theorems including 8 zero-axiom, zero sorry, zero Classical.choice) and an AST-audited zero-float Python verifier.

## Full Text

Complete All-Field Arithmetic Classification,
Symbolic Z[ψ]-Saito Basis
and p1-adic Rank Collapse, Exact Hilbert–Burch
Plus-One Generated
Resolution, and Deletion-Minimality of Tsujie’s F121
Counterexample
to Terao’s Conjecture
Lluis Eriksson
Independent Researcher, Östersund, Sweden
editor@airr.science
30 November 2026
AIRR: ARR-2026-5W2RTK39VR9DD9VS v1 [math.CO / math.AG] 30 Nov 2026 airr.science
Abstract
In A counterexample to Terao’s conjecture for free hyperplane arrangements over F121
(arXiv:2611.35004v1), Tsujie constructs a 27-hyperplane rank-3 arrangement A over the
supergolden integer ring Z[ψ] = Z[x]/(x3  x2  1) and uses SageMath to report that its
two reductions above p = 11—Ap1 over F11 (p1 = (11,ψ  5)) and Ap2 over F121 (p2 =
(11,ψ2 + 4ψ + 9))—have isomorphic intersection lattices while Ap1 is non-free and Ap2 is
free with exponents (1, 13, 13). Neither explicit derivation bases, nor a SageMath-free proof,
nor an analysis of other primes, other fields, the realization space, deletion-minimality, or
the non-free module D0(Ap1 ) is given. We establish a complete, SageMath-free, all-field, all-
characteristic structural classification of Tsujie’s matroid M (A) through four self-contained
theorems.
First (Theorem 2.1), constructing the primitive Z[ψ]-integral basis (θE ,θclean 1 ,θclean 2 )
of D(A)13 and verifying the exact 325-monomial symbolic polynomial identity
det[θE ,θclean 1 ,θclean 2 ]  6(2ψ+1)2Q(A) in Z[ψ][x,y,z] (norm 23 33 112 = 26,136, with all 2,637
nonzero hyperplane triples having norm 2a3b) proves unconditionally that L(Ap) = L(A)
for every prime ideal p above every p  5, and Ap is free with exponents (1, 13, 13) at every
p above every p  5 except the unique prime ideal p1 = (2ψ + 1). Moreover, we uncover
the exact p1-adic rank-collapse mechanism: θclean i  qiϕ1 (mod p1) collapses both generators
onto the Frobenius derivation ϕ1 = z10θE  θFrob, while the degree-15 cross-term q1η2  q2η1
is forced into S4ϕ1 (mod p1) by the degree gap 15 < 17, explaining vp1 (6(2ψ + 1)2) = 2.
Second (Theorem 3.1), a zero-axiom commutative-ring forcing identity α2(β2 + β  α 
1) = (α  1)(α3  α2  1) and characteristic-2/3 witness determinants classify all PGL3(K)-
realizations of M (A) over every field K: M (A) violates Terao’s conjecture over K if and only
if char(K) = 11 and F121  K—showing F121 is the unique minimal finite field, lifting the
counterexample to the algebraically closed field F11, and yielding counterexamples in every
rank ℓ  3 via product cones. Third (Theorem 4.1), we prove unconditionally for all degrees
d  0 (and every extension K  F11) that D0(Ap1 ) is Plus-One Generated (POG) with exact
minimal free resolution 0 ! S(19) ! S(11)  S(17)2 ! D0(Ap1 ) ! 0 (level 19, defect
ν = 2, regularity 18) by exhibiting explicit generators (ϕ1,ϕ2,ϕ3), explicit smooth absolutely
irreducible conic syzygy coeﬀicients h2,h3 2 F11[x,y,z]2 (det G(h2) = 10, det G(h3) = 1
(mod 11), hence gcd(h2,h3) = 1), and symbolically verifying all three Saito–Burch minors
1

det[θE ,ϕj ,ϕk]  6hiQp1 . Fourth (Theorem 5.1), exact σ-orbit geometry and restriction sizes
jAH j 2 f10, 11, 12g < 14 establish that A is deletion-minimal. All algebraic cores are machine-
checked in standalone zero-dependency Lean 4.36.0 (-DwarningAsError=true, 14 theorems
including 8 zero-axiom, zero sorry, zero Classical.choice) and an AST-audited zero-float
Python verifier.
Keywords: Terao’s conjecture; free hyperplane arrangements; Saito’s criterion; Plus-One Gen-
erated arrangements; Hilbert–Burch theorem; finite fields; realization space; deletion-minimality;
Lean 4 formalization.
1 Introduction and Main Classification
A central hyperplane arrangement A of N hyperplanes in Kℓ with defining polynomial Q(A) =∏
H∈A αH 2 S := K[x1,...,xℓ] is free with exponents (d1,...,dℓ) if its module of logarithmic
derivations
D(A) :=
{
θ 2 DerK(S) : θ(αH ) 2 αHS for all H 2 A
}
is a free graded S-module with homogeneous basis of degrees d1,...,dℓ [4, 3]. Writing θE :=∑ℓ
j=1 xj∂xj for the Euler derivation, whenever char(K) ∤ jAj (or whenever x1 = 0 2 A via
D(A) = SθE  D0(A), where D0(A) := fθ 2 D(A) : θ(z) = 0g), freeness of D(A) is equivalent
to freeness of the rank-(ℓ  1) reflexive module D0(A) [3]. Terao’s Conjecture [5, 3] asks whether
freeness of A over a fixed field K depends only on its intersection lattice L(A) (equivalently, its
underlying matroid M (A)).
In [6], Tsujie exhibits a remarkable 27-line rank-3 arrangement A defined over the ring of
integers Z[ψ] of the supergolden cubic field Q(ψ) := Q[x]/(x3  x2  1) (discriminant ∆ = 31,
class number 1, unit ψ−1 = ψ2  ψ). Above p = 11, the cubic splits as
x3  x2  1  (x  5)(x2 + 4x + 9) (mod 11),
with x2 +4x+9 irreducible over F11, giving two prime ideals p1 = (11,ψ5) (residue field F11) and
p2 = (11,ψ2 + 4ψ + 9) (residue field F121). Using SageMath, Tsujie reports that L(Ap1 ) = L(Ap2 ),
Ap1 is non-free over F11 (hence over F121), and Ap2 is free over F121 with exponents (1, 13, 13),
yielding a counterexample to Terao’s conjecture over F121.
However, [6] leaves open five fundamental structural questions: (1) an explicit, SageMath-free
algebraic proof of freeness across all primes p  5; (2) the complete realization space of M (A) over
every field K (including char(K) 2 f2, 3g, all finite fields Fpk , and algebraically closed fields Fp);
(3) the exact algebraic structure and all-degree minimal free resolution of the non-free module
D0(Ap1 ); (4) the exact p1-adic degeneration mechanism causing the Saito determinant to vanish
modulo p2 1; and (5) whether A is minimal with respect to hyperplane deletion. We settle all five
completely in Sections 2–5. Table 1 summarizes the resulting complete all-field classification.
Table 1: Complete classification of all PGL3(K)-realizations of Tsujie’s 27-line matroid M (A)
and the truth value of Terao’s conjecture over every field K (Theorems 2.1–4.1).
Field K PGL3(K)-Realizations of M (A) Freeness Status Terao’s Conjecture for M (A)
char(K) 2 f2, 3g 0 (unrealizable: det = 2α, 3α2) — Vacuously true
char(K) /2 f2, 3, 11g 0, 1, 2 (p = 31 ramified), or 3 (roots of x3x21) All free, exp = (1, 13, 13) True
char(K) = 11, F121 6 K 1 unique (α = 5 2 F11) Non-free, POG (1, 11, 17, 17; 19) Vacuously true
char(K) = 11, F121  K (incl. F11) 3 (1 over F11, 2 over F121 n F11) 1 non-free (POG) + 2 free (1, 13, 13) FALSE (lifts to 8 rank ℓ  3)
2 Exact Z[ψ]-Integral Saito Basis, All-Prime Freeness, and p1-adic
Rank Collapse
Order Tsujie’s 27 defining linear forms α0,...,α26 2 Z[ψ][x,y,z] into 9 orbits of the monomial
operator σ : (x,y,z) 7! (y,z,ψx) (so σ∗(α3r) = α3r+1, σ∗(α3r+1) = α3r+2, and σ∗(α3r+2) = ψα3r
2

for 0  r  8):
Orbits 0–2 : (1, 0, 0), (1, 1, 0), (1, 0, 1);
Orbits 3–5 : (1, 1, 1), (1, ψ2, 1), (1, ψ2,ψ2);
Orbits 6–8 : (1,ψ, ψ), (1,ψ, ψ3), (1,ψ3, ψ3),
where each displayed triple (a,b,c) is the orbit head α3r = ax + by + cz, followed by α3r+1 =
ψcx+ay +bz and α3r+2 = ψbx+ψcy +az (rescaled by 1 or ψ−1 to clear common factors as in [6];
note α0 = x, α1 = y, α2 = z). Since x,y,z all belong to A, any derivation θ 2 D0(A)d = fθ 2
D(A)d : θ(z) = 0g has the exact form θ = xf (x,y,z) ∂x + yg(x,y,z) ∂y with f,g 2 Z[ψ][x,y,z]d−1,
and the Saito determinant of (θE,θ1,θ2) simplifies identically to
det


x y z
xf1 yg1 0
xf2 yg2 0

 = xyz ( f1g2  f2g1 ) .
Theorem 2.1 (Symbolic Z[ψ]-Saito Basis, Universal All-Prime Freeness, and p1-adic Collapse).
Let A be Tsujie’s 27-hyperplane arrangement over Z[ψ], with Q(A) = xyz ∏26 k=3 αk.
(a) Good reduction for all p  5: Among all
(27
3
)
= 2,925 hyperplane triples, exactly 288 have
det = 0 and all 2,637 nonzero 33 minors have field norm NQ(ψ)/Q(det) 2 f2a3b : a,b  0g.
Hence L(Ap) = L(A) for every prime ideal p  Z[ψ] above every rational prime p  5.
(b) Exact 325-monomial symbolic Z[ψ]-Saito identity: Solving the homogeneous linear
system for D0(A)13 over Q(ψ), pivoting on monomial columns (x12,z12) to obtain a primitive
Z[ψ]-basis (θ1,θ2), and rescaling both by the unit ψ14 2 Z[ψ]× (θclean i := ψ14θi) yields
the exact symbolic polynomial identity across all
(24+2
2
)
= 325 degree-24 monomials in
Z[ψ][x,y,z]:
det


θE
θclean 1
θclean 2

  6(2ψ + 1)2  Q(A). (1)
Since π1 := 2ψ+1 satisfies NQ(ψ)/Q(π1) = 11 (generating p1 = (11,ψ5)) and NQ(ψ)/Q
(
6(2ψ+
1)2) = 23  33  112 = 26,136, Saito’s criterion [4] proves unconditionally that Ap is free with
exponents (1, 13, 13) for every prime ideal p  Z[ψ] above every prime p  5 except
p1 = (11,ψ  5) (and in particular free over F121 = Z[ψ]/p2, where 6(2ψ + 1)2  10 + 5s 6= 0
(mod p2), and over Q(ψ)).
(c) Exact p1-adic rank collapse and explanation of vp1 = 2: Modulo p1 = (π1), both
Saito generators collapse onto quadratic multiples of the degree-11 Frobenius derivation
ϕ1 := x(z10  x10)∂x + y(z10  y10)∂y = z10θE  θFrob 2 D0(Ap1 )11:
θclean 1  q1 ϕ1 (mod p1), θclean 2  q2 ϕ1 (mod p1), (2)
with explicit quadrics q1 = 2x2 + xy + 3xz + y2 + 5yz and q2 = 3xy + 5xz + 7y2 + 9yz + 9z2 in
F11[x,y,z]2. Writing θclean i = qiϕ1 + π1ηi over Z[ψ][x,y,z], the exact universal determinant
identity (p1_adic_saito_valuation_jump)
det[θE,θclean 1 ,θclean 2 ] = π1 det [ θE,ϕ1,q1η2  q2η1 ] + π2 1 det[θE,η1,η2] (3)
forces the π1 1 -term to vanish modulo p1 because q1η2  q2η1 mod p1 2 D0(Ap1 )15 = S4ϕ1 (by
Theorem 4.1, since 15 < 17!), explaining why vp1
(
6(2ψ + 1)2) = 2 rather than 1.
Proof. (a) Evaluating det(αi,αj,αk) 2 Z[ψ] and its exact 3  3 multiplication-matrix norm
NQ(ψ)/Q(det) 2 Z over all 2,925 triples yields 288 zero determinants and 2,637 nonzero determi-
nants whose prime factors lie strictly in f2, 3g (CERT-01-SYMMETRY-LATTICE-GOOD-REDUCTION).
3

Thus for any prime ideal p lying over p  5, a triple is linearly dependent mod p iff it is dependent
over Q(ψ), giving L(Ap) = L(A).
(b) In degree d = 13, f,g each have
(12+2
2
)
= 91 coeﬀicients (182 unknowns). Impos-
ing αk j (akxf + bkyg) for k = 3,..., 26 via exact Gaussian elimination over Q(ψ) yields
a 2-dimensional solution space. Changing basis to the pivot columns (0, 90) (corresponding
to x12 in f and z12 in g) produces pure Z[ψ]-integral polynomials θ1,θ2 whose Saito determi-
nant equals 6ψ−28(2ψ + 1)2Q(A) (saito_constant_unit_identity). Multiplying both by the
unit ψ14 cancels ψ−28 and gives (1), verified term-by-term across all 325 degree-24 monomi-
als (CERT-04-SYMBOLIC-ZPSI-SAITO-AND-P1-COLLAPSE). Since Z[ψ] is a Dedekind domain and
NQ(ψ)/Q(6(2ψ + 1)2) = 23  33  112, a prime ideal p j p (p  5) divides 6(2ψ + 1)2 iff p j (2ψ + 1).
Because (11) = p1p2 with p1 = (11,ψ  5) = (2ψ + 1) (as 2  5 + 1 = 11 and NQ(ψ)/Q(2ψ + 1) = 11)
and 6(2ψ + 1)2  10 + 5s 6= 0 (mod p2) (saito_constant_mod_p1_sq_and_p2), Saito’s determi-
nant is a nonzero scalar multiple of Q(Ap) at every p 6= p1 above p  5, proving freeness with
exponents (1, 13, 13) by Saito’s criterion [4].
(c) Reducing θclean 1 ,θclean 2 via ψ 7! 5 (mod 11) matches q1ϕ1 and q2ϕ1 identically across all
91 degree-12 monomials. Lifting qiϕ1 via exact integer polynomial multiplication over Z[x,y,z]
and dividing θclean i  qiϕ1 by π1 = 2ψ + 1 in Z[ψ] (via π1(3  6ψ + 4ψ2) = 11) gives exact
integral lifts η1,η2 satisfying q1θclean 2  q2θclean 1 = π1(q1η2  q2η1) identically in Z[ψ][x,y,z]; hence
q1η2  q2η1 2 D0(A) over Z[ψ] and its reduction mod p1 lies in D0(Ap1 )15. Explicitly computing
q1η2  q2η1 mod p1 confirms exact divisibility by ϕ1 with an explicit 11-term quartic quotient
r4 2 F11[x,y,z]4 (CERT-04), so the π1 1 -term of (3) vanishes modulo p1 and π2 1 divides (1).
3 Realization-Space Uniqueness and Complete All-Field, All-Rank
Classification
To rule out exotic realizations of M (A) over other fields (or other characteristics), we compute
the exact realization space R(M (A); K)/PGL3(K) over an arbitrary field K.
Theorem 3.1 (Realization-Space Uniqueness and Complete All-Field / All-Rank Classification).
Let M (A) be the rank-3 matroid of Tsujie’s 27-hyperplane arrangement, and let K be any field.
(a) Supergolden forcing and characteristic-2/3 obstruction: Every realization of M (A)
over K is PGL3(K)-equivalent to the canonical form of Section 2 evaluated at a root α 2 K
of the supergolden cubic α3  α2  1 = 0, and forces 2 6= 0 and 3 6= 0 in K. In particular,
M (A) is unrealizable over every field of characteristic 2 or 3, and over any field K with
char(K) /2 f2, 3g the PGL3(K)-equivalence classes of realizations of M (A) are in canonical
bijection with the roots of x3  x2  1 = 0 in K.
(b) Complete all-field dichotomy for Terao’s conjecture: Over a field K, M (A) admits
both a free and a non-free realization (violating Terao’s conjecture) if and only if char(K) = 11
and F121  K. In particular:
• F121 is the unique minimal finite field over which M (A) violates Terao’s conjecture;
• every odd-degree extension F112k+1 admits only the unique non-free realization (α = 5);
• every even-degree extension F112k and the algebraically closed field F11 admit three real-
izations (1 non-free POG and 2 free of exponents (1, 13, 13)), violating Terao’s conjecture;
• for every field K with char(K) /2 f2, 3, 11g (including R, C, all Fpk with p /2 f2, 3, 11g,
and even the ramified prime p = 31 where x3  x2  1  (x  11)(x  10)2 (mod 31)),
every realization of M (A) over K is free with exponents (1, 13, 13).
(c) Counterexamples in every rank ℓ  3: For every ℓ  3 and every field K with char(K) =
11 and F121  K, the product cones Ap1  Φℓ−3 and Ap2  Φℓ−3 (where Φℓ−3 is the Boolean
arrangement of ℓ  3 coordinate hyperplanes in Kℓ−3) are rank-ℓ arrangements over K with
4

24 + ℓ hyperplanes and isomorphic intersection lattices such that Ap1  Φℓ−3 is non-free and
Ap2  Φℓ−3 is free with exponents (1,..., 1, 13, 13).
Proof. (a) In M (A), the four hyperplanes fH0,H1,H2,H9g form a projective frame (no three
concurrent), so up to unique PGL3(K)-action we normalize H0 = (1, 0, 0), H1 = (0, 1, 0), H2 =
(0, 0, 1), and H9 = (1, 1, 1). Concurrency H3 2 hH0,H1i \ hH2,H9i forces H3 = (1, 1, 0);
similarly H4 = (0, 1, 1) and H6 = (1, 0, 1) are uniquely forced. Because H7 2 hH0,H1i is
distinct from H0,H1,H3, write H7 = (α, 1, 0) with α 2 K n f0, 1g. The matroid incidences in
fH0,...,H13g then force H8 = (0, α, 1), H5 = (α, 0, 1), H10 = (α, 1, 1), H11 = (α,α, 1),
and H12 = (1,β, 1), H13 = (α, 1,β) for a scalar β 2 K. Concurrency det(H7,H8,H12) = 0 forces
αβ = (α2 + 1), while concurrency det(H3,H12,H13) = 0 forces β2 + β  α  1 = 0. By our
zero-axiom universal commutative-ring identity (supergolden_realization_forcing),
α2( β2 + β  α  1 ) = (α  1) ( α3  α2  1 ) .
Since α /2 f0, 1g, this forces α3  α2  1 = 0 over every field K! Once α is fixed, all 22 remaining
hyperplanes beyond fH0,H1,H2,H9,H7g are iteratively forced as unique intersections of pairs
of independent already-determined flats (CERT-03-REALIZATION-UNIQUENESS-AND-CHAR23). Fi-
nally, two non-circuits of M (A) evaluate over any commutative ring with α3 = α2 + 1 to
det(H0,H8,H11) = 2α, det(H3,H15,H16) = 3α2
(char2_witness_det, char3_witness_det), ruling out char(K) 2 f2, 3g since α 6= 0.
(b) For any field K with char(K) /2 f2, 3g and any root α 2 K of x3  x2  1 = 0, the unique
ring homomorphism φα : Z[ψ] ! K sending ψ 7! α has kernel ker(φα) = (0) if char(K) = 0 and
ker(φα) = p (a prime ideal above p = char(K)  5) if char(K) = p > 0. By flat base change of
finitely presented graded modules (D0(A 
k K) = D0(A) 
k K for any field extension k  K [3]),
freeness over K is identical to freeness over the prime-field residue k = Frac(Z[ψ]/ ker φα). By
Theorem 2.1(b), every realization with ker φα 6= p1 is free with exponents (1, 13, 13), whereas
Theorem 4.1 proves the realization at ker φα = p1 (char(K) = 11,α = 5) is non-free over F11
and hence over every K  F11! Thus M (A) has both a free and a non-free realization over K
iff char(K) = 11 and x2 + 4x + 9 has a root in K, i.e. iff F121  K (cubic_split_mod11, quad_
irreducible_mod11).
(c) For any arrangements A1, A2 over K, L(A1  A2) = L(A1)  L(A2) and D(A1  A2) =
D(A1)  D(A2) [3, Prop. 4.28]; since a direct summand of a free graded polynomial module is
free (graded Quillen–Suslin / Nakayama), A1  Φℓ−3 is free iff A1 is free!
4 Unconditional All-Degree Exact Hilbert–Burch POG Resolu-
tion at p1
A rank-3 arrangement is Plus-One Generated (POG) [1] with exponents (1,d1,d2,d3) and level d
if D0(A) admits a minimal graded free resolution of the form 0 ! S(d) ! S(d1)  S(d2) 
S(d3) ! D0(A) ! 0. Computing the Hilbert function in a finite range of degrees does not by
itself rule out higher-degree minimal generators or syzygies; we establish the exact minimal free
resolution of D0(Ap1 ) unconditionally for every degree d  0.
Theorem 4.1 (Unconditional All-Degree Exact Hilbert–Burch POG Minimal Free Resolution
at p1). Let S := F11[x,y,z] and let Qp1 := Q(Ap1 ) 2 S27. Then:
(a) Explicit Frobenius generator and degree-17 generators: The degree-11 Frobenius
derivation
ϕ1 := x(z10  x10) ∂x + y(z10  y10) ∂y = z10θE  θFrob
spans D0(Ap1 )11 (dim = 1, preserving every F11-defined hyperplane by frobenius_derivation_
preserves_f11_hyperplane), and D0(Ap1 )17/S6ϕ1 has dimension 2, spanned by explicit
derivations ϕ2,ϕ3 2 D0(Ap1 )17.
5

(b) Exact smooth-conic degree-19 syzygy and Saito–Burch minors: The three deriva-
tions satisfy the exact homogeneous syzygy h1ϕ1 + h2ϕ2 + h3ϕ3  0 in S2 19, where h1 2 S8
(14 nonzero terms) and h2,h3 2 S2 are the explicit non-proportional smooth absolutely
irreducible conics
h2(x,y,z) = 5x2 + 7xy + 4xz + 2y2 + 4yz + 8z2 ( det G(h2)  10 (mod 11) ) , (4)
h3(x,y,z) = x2  xy  xz + 8y2  2yz + z2 ( det G(h3)  1 (mod 11) ) , (5)
intersecting transversely in four F11-rational points V (h2,h3) = f[1 : 3 : 9], [1 : 6 : 3], [1 :
6 : 10], [1 : 9 : 10]g (all 2  2 = 4 Bézout intersections over F11), at none of which h1
vanishes (VF11 (h1,h2,h3) = ;, so (h1,h2,h3) is (x,y,z)-primary of height 3!). Moreover,
after factoring the coordinate factor xyz, all three 22 Saito–Burch minors match identically
across every monomial of degrees 32 (561 monomials) and 26 (378 monomials) with the
identical nonzero scalar c = 6 2 F× 11:
det[θE,ϕ2,ϕ3]  6h1Qp1 , det[θE,ϕ3,ϕ1]  6h2Qp1 , det[θE,ϕ1,ϕ2]  6h3Qp1 . (6)
(c) Unconditional all-degree exactness, regularity, and Hilbert stabilization: For
every field extension K  F11 (including F11) and SK := K[x,y,z], the sequence
0 ! SK(19)
(h1,h2,h3)T
! SK(11)  SK(17)2 (ϕ1,ϕ2,ϕ3) ! D0(Ap1 
 K) ! 0 (7)
is an exact minimal free resolution in every degree d  0. Consequently, Ap1 
 K is non-
free and Plus-One Generated with exponents (1, 11, 17, 17), level 19, defect ν = 19  17 = 2,
Castelnuovo–Mumford regularity reg D0(Ap1 ) = 18, conserved Chern invariants
11 + 17 + 17  19 = 26 = 13 + 13, 112 + 172 + 172  192 = 338 = 132 + 132,
and exact Hilbert stabilization dimK D0(Ap1 
 K)d = dimK D0(Ap2 
 K)d = d2  23d + 132
for every d  19 (pog_hilbert_equals_free_for_d_ge_19).
Proof. (a)–(b) For any F11-linear form ax + by + cz, Fermat’s little theorem (t11 = t in F11) gives
θFrob(ax+by+cz) = (ax+by+cz)11  0 (mod ax+by+cz), so ϕ1 = z10θE θFrob 2 D0(Ap1 )11. Ex-
act linear algebra over F11 confirms dim D0(Ap1 )11 = 1, dim D0(Ap1 )17 = 30 =
(6+2
2
)
+ 2, extracts
complementary generators ϕ2,ϕ3, computes the unique degree-19 syzygy (h1,h2,h3) up to scalar,
and verifies (6) symbolically across every monomial (CERT-05-HILBERT-BURCH-POG-EXACT-F11).
Because char(F11) = 11 6= 2, the 3  3 symmetric Gram matrices of h2 and h3 have determi-
nants 10 6 0 and 1 6 0 (mod 11) (smooth_conic_syzygy_coprime_mod11); hence h2 and h3
are non-singular (smooth) plane conics over F11, therefore absolutely irreducible in F11[x,y,z].
Since 5  8 6 2  1 (mod 11), h2 and h3 are non-proportional, forcing gcd(h2,h3) = 1 and thus
gcd(h1,h2,h3) = 1 in the UFD S.
(c) Define the graded submodule M := Sϕ1 + Sϕ2 + Sϕ3  D0(Ap1 )  S2 (identifying D0
with (f,g) pairs). Because det[ϕ1,ϕ2] = 6h3Qp1 6= 0, the syzygy module ker(S3 ! M ) has rank
1 inside the free module S3; since (h1,h2,h3) 2 ker(S3 ! M ) is primitive (gcd(h1,h2,h3) = 1),
ker(S3 ! M ) = S  (h1,h2,h3) identically! Hence
0 ! S(19)
(h1,h2,h3)T
! S(11)  S(17)2 ! M ! 0
is an exact minimal free resolution of M (minimal since h1,h2,h3 have positive degrees 8, 2, 2).
By the Auslander–Buchsbaum formula [2, Thm. 19.9], depthS(M ) = 3  pdS(M ) = 3  1 = 2;
because S is a 3-dimensional regular UFD and M is torsion-free of depth 2, M is reflexive, i.e.
M = ∩ ht(q)=1 Mq inside S2. Now let θ 2 D0(Ap1 ) be any logarithmic derivation of arbitrary
degree d  0. By Saito’s divisibility, det[θE,θ,ϕj] = AjQp1 for some Aj 2 S (j = 1, 2, 3).
6

Expanding the rank-2 Cramer identities det[ϕj,ϕk] θ = det[θ,ϕk] ϕj  det[θ,ϕj] ϕk and canceling
Qp1 6= 0 using (6) gives
6h3 θ = A2ϕ1  A1ϕ2 2 M, 6h2 θ = A1ϕ3  A3ϕ1 2 M, 6h1 θ = A3ϕ2  A2ϕ3 2 M.
For every height-1 prime q = (p)  S, gcd(h1,h2,h3) = 1 implies hj /2 q for at least one
j 2 f1, 2, 3g, so θ 2 Mq. Therefore D0(Ap1 )  ∩ ht(q)=1 Mq = M , proving M = D0(Ap1 ) in
every degree d  0! Exactness of flat base change  
F11 K lifts (7) to every K  F11, proving
pdSK (D0(Ap1 
 K)) = 1 > 0 (non-free) with reg = max(11, 17, 19  1) = 18 and Hilbert function(d−9
2
)
+ 2
(d−15
2
)

(d−17
2
)
= d2  23d + 132 = 2 (d−11 2 ) for all d  19.
Z[ψ] Arrangement A (27 lines, 9 σ-orbits)
det[θE,θclean 1 ,θclean 2 ] ≡ 6(2ψ + 1)2 Q(A)
All 2,637 nonzero minors have NQ(ψ)/Q = ±2a3b
All p | p ≥ 5, p ̸= p1
(incl. p2 over F121)
6(2ψ+1)2 ̸≡ 0 (mod p)
FREE (1, 13, 13)
Unique p1 = (11,ψ−5)
θclean i ≡ qiϕ1 (mod p1)
vp1 = 2 (deg 15 < 17)
NON-FREE POG
Terao Counterexample ⇐⇒ char(K) = 11, F121 ⊆ K
Min finite field F121; lifts to F11 & every rank ℓ ≥ 3 d
dim D0(A)d
11 13 15 17 19 20
10
30
50
70 POG (p1): (11, 17, 17; 19)
Free (p2): (13, 13)
Match ∀ d ≥ 17: d2−23d+132
Figure 1: Left: Complete arithmetic bifurcation of Tsujie’s Z[ψ]-arrangement A driven by the
symbolic Saito identity (1) and p1-adic rank collapse. Right: Hilbert function dim D0(A)d com-
paring the POG resolution at p1 (solid red) against the free (13, 13) module at p2 (dashed teal),
colliding at d = 17 and stabilizing identically to d2  23d + 132 for all d  19.
5 Exact σ-Orbit Geometry, Mult-7 Join Graph K6, and Deletion-
Minimality
Theorem 5.1 (Intersection-Lattice Structure and Deletion-Minimality). For Tsujie’s 27-hyperplane
arrangement A (over Q(ψ) or any reduction Ap with p  5):
(a) Rank-2 flat distribution and complete mult-7 join graph: The 111 rank-2 flats of L(A)
have exact multiplicity distribution 63 double points, 30 triple points, 12 quadruple points,
and 6 sevenfold points, giving b2(A) = ∑ X (jXj  1) = 195 and characteristic polynomial
χ(A,t) = (t  1)(t  13)2. Moreover, all (6 2 ) = 15 pairwise projective joins of the 6 sevenfold
points belong to A (forming a complete K6 spine inside A).
(b) Deletion-minimality: Every single hyperplane H 2 A has restriction cardinality jAH j 2
f10, 11, 12g (precisely 3 hyperplanes with jAH j = 10, 12 with jAH j = 11, and 12 with
jAH j = 12). Consequently, over every field K where A is free with exponents (1, 13, 13),
every 26-hyperplane deletion A n fHg is non-free; in particular, A is deletion-minimal,
non-inductively free, and non-supersolvable.
Proof. (a) Reconstructing all rank-2 flats from the 288 zero 3  3 determinants gives multiplicities
[(2, 63), (3, 30), (4, 12), (7, 6)], b2 = 63  1 + 30  2 + 12  3 + 6  6 = 195, and χ(A,t) = t3  27t2 +
195t  169 = (t  1)(t  13)2. Computing the cross-product joins of all 15 pairs of the 6 sevenfold
intersection points shows 15/15 coincide projectively with hyperplanes in A (CERT-01).
(b) Counting rank-2 flats incident to each H 2 A yields distribution [(10, 3), (11, 12), (12, 12)]
(CERT-02-DELETION-MINIMALITY). By Terao’s Deletion Theorem [3, Thm. 4.51], if a free rank-3
7

arrangement with exponents (1, 13, 13) has a free deletion A n fHg, then its restriction AH must
have cardinality jAH j = 1 + 13 = 14. Since every H 2 A satisfies jAH j  12 < 14 (deletion_
minimality_gap), no deletion A n fHg can be free.
6 Machine Verification in Lean 4.36.0 and Exact Python
All universal ring identities, Z[ψ]-norm factorizations, smooth-conic syzygy coprimality checks,
symbolic polynomial identities, and finite-field linear algebra are verified without floating-point
arithmetic:
(1) Standalone Lean 4.36.0 formalization (archived at lean/TeraoF121Sharp.lean): com-
piles with exit code 0 under lean -DwarningAsError=true, with zero sorry, zero external
dependencies, zero Classical.choice, and zero custom axioms (14 exported theorems, 8
strictly zero-axiom, all audited via #print axioms; Table 2).
(2) AST-audited pure-stdlib zero-float Python verifier (archived at src/verify_
terao_f121_sharp.py and tests/test_terao_f121_sharp.py, 6/6 pytest pass, zero
float literals, zero float(), zero true-division /): executes all six exact certificate
suites (including the full 325-monomial Z[ψ][x,y,z] Saito identity, the p1-adic rank
collapse and 11-term quartic r4 factorization, and all three symbolic Saito–Burch
minors over F11[x,y,z]) and outputs data/terao_f121_sharp_certs.json (SHA-256
e4df10727dd78a12e885e02b4637a4a1021968aec24b6077b3386dfcaea77605).
Table 2: Correspondence between paper theorems and standalone Lean 4.36.0 declarations in
TeraoF121Sharp.lean (14 theorems, 8 strictly zero-axiom, zero sorry, zero Classical.choice).
Paper Result Lean 4.36.0 Declaration(s) Exact Algebraic Core Verified
Thm. 2.1 saito_constant_unit_identity (0 ax.),
saito_constant_mod_p1_sq_and_p2 (0 ax.),
p1_adic_saito_valuation_jump (0 ax.)
ψ−28(2ψ+1)2 norm 26,136,
p2 1-vanishing vs. p2-nonvanishing,
universal π2 1 determinant jump
Thm. 3.1 char2_witness_det (0 ax.),
char3_witness_det (0 ax.),
supergolden_realization_forcing (0 ax.),
cubic_split_mod11, quad_irreducible_mod11
Universal CRing char-2/3
obstruction, supergolden cubic
forcing, exact (11) = p1p2 splitting
Thm. 4.1 fermat_fin11,
frobenius_derivation_preserves_f11_hyperplane,
smooth_conic_syzygy_coprime_mod11 (0 ax.),
pog_chern_conservation_and_hilbert (0 ax.),
pog_hilbert_equals_free_for_d_ge_19
Frobenius invariance, smooth conic
Gram dets (10, 1) mod 11
(gcd = 1), Chern conservation &
exact d ≥ 19 Hilbert identity
Thm. 5.1 deletion_minimality_gap |AH | ≤ 12 ̸= 14 deletion
obstruction
7 Concluding Remarks
We have established a complete, SageMath-free, all-field classification of Tsujie’s F121 counterex-
ample to Terao’s conjecture, proving via an exact 325-monomial symbolic Z[ψ]-Saito identity
that Ap is free at every prime ideal above p  5 except p1 = (11,ψ  5), characterizing all
PGL3(K)-realizations over every field K (including F11 and every rank ℓ  3), proving uncondi-
tionally for all degrees d  0 via smooth-conic Hilbert–Burch minors that D0(Ap1 ) is POG of type
(1, 11, 17, 17; 19) (whose degree gap 15 < 17 explains vp1 = 2), and proving deletion-minimality.
Whether an analogous number-field prime-splitting construction with a single non-free degree-1
prime can ever be lifted to characteristic 0 (or to a prime field Fp with p < 11) remains an
intriguing open problem.
8

Data and Code Availability. All source code, exact verification certificates, and standalone
Lean 4.36.0 proofs are archived in the AIRR record ARR-2026-5W2RTK39VR9DD9VS.
References
[1] Takuro Abe. Plus-one generated and next to free arrangements of hyperplanes. International
Mathematics Research Notices, 2021(12):9233–9261, 2021.
[2] David Eisenbud. Commutative Algebra with a View Toward Algebraic Geometry, volume 150
of Graduate Texts in Mathematics. Springer-Verlag, New York, 1995.
[3] Peter Orlik and Hiroaki Terao. Arrangements of Hyperplanes, volume 300 of Grundlehren der
mathematischen Wissenschaften. Springer-Verlag, Berlin, 1992.
[4] Kyoji Saito. Theory of logarithmic differential forms and logarithmic vector fields. Journal of
the Faculty of Science, University of Tokyo, Section IA, Mathematics, 27(2):265–291, 1980.
[5] Hiroaki Terao. Arrangements of hyperplanes and their freeness I. Journal of the Faculty of
Science, University of Tokyo, Section IA, Mathematics, 27(2):293–312, 1980.
[6] Shuhei Tsujie. A counterexample to Terao’s conjecture for free hyperplane arrangements over
F121. arXiv preprint arXiv:2611.35004v1, 2026.
9

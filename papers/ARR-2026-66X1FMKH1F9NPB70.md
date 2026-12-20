# Unitary-Shift Collapse, Fejer-Riesz Polar Duality, Degree-10 Bilocal Facets, and a Four-Dimensional Quantum-versus-Bilocal Volume Comparison in the S3-Symmetric Tripartite (3,2,2) Correlator Body

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-66X1FMKH1F9NPB70/](https://airr.science/papers/ARR-2026-66X1FMKH1F9NPB70/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-66X1FMKH1F9NPB70/ARR-2026-66X1FMKH1F9NPB70-v1.pdf](https://airr.science/papers/ARR-2026-66X1FMKH1F9NPB70/ARR-2026-66X1FMKH1F9NPB70-v1.pdf)
- **AIRR Identifier:** `ARR-2026-66X1FMKH1F9NPB70` (`v1`) · **Date:** `2026-12-19` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics, Mathematics and Formal Verification, Formal verification
- **Keywords:** mathematics, exact rational verification, Lean 4, msif4c23v2
- **AIRR-RATING-1.4 Screening:** 5.20/10 (5★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr202666x1fmkh1f9npb70.v1](https://n2t.net/ark:/77985/a1arr202666x1fmkh1f9npb70.v1)

## How to Cite

> Lluis Eriksson (2026). Unitary-Shift Collapse, Fejer-Riesz Polar Duality, Degree-10 Bilocal Facets, and a Four-Dimensional Quantum-versus-Bilocal Volume Comparison in the S3-Symmetric Tripartite (3,2,2) Correlator Body. AIRR.SCIENCE, ARR-2026-66X1FMKH1F9NPB70 (v1). https://airr.science/papers/ARR-2026-66X1FMKH1F9NPB70/

```bibtex
@article{arr_2026_66x1fmkh1f9npb70,
  author  = {Lluis Eriksson},
  title   = {{Unitary-Shift Collapse, Fejer-Riesz Polar Duality, Degree-10 Bilocal Facets, and a Four-Dimensional Quantum-versus-Bilocal Volume Comparison in the S3-Symmetric Tripartite (3,2,2) Correlator Body}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-66X1FMKH1F9NPB70 (v1)},
  url     = {https://airr.science/papers/ARR-2026-66X1FMKH1F9NPB70/},
}
```

## Abstract

We study the four-dimensional S_3-symmetric full-correlator slice of the tripartite (3,2,2) Bell scenario, with coordinates x = (x_0, x_1, x_2, x_3) [-1,1]^4, where x_k averages the three-party correlators of Hamming weight k. First, the local body is a linear image of the cross-polytope B_1^4 with 8 vertices and 16 facets. We show that these 16 facets are exactly the 16 S_3-symmetric Werner-Wolf-Zukowski-Brukner (WWZB) inequalities: 4 trivial ones x_0 1, x_3 1, 4 Mermin inequalities and 8 further ones. We also give _4() = 12827 and _4(^) = 94, so that M_0() = 323, as for every linear image of B_1^4. The S_3-projection of the Svetlichny non-signaling bilocal polytope has 12 vertices and 20 facets: 8 hypercube facets, 4 Svetlichny facets and 8 degree-10 facets (x_0 3x_1 + 9x_2 3x_3) 10 and (3x_0 9x_1 - 3x_2 x_3) 10. Each degree-10 facet lifts to a facet of the 8-dimensional full-correlator Svetlichny polytope. We do not claim that these inequalities are new relative to the complete facet classifications of tripartite bilocal polytopes. Exactly, _4() = 323 and _4(()^) = 1110. Second, a unitary-shift argument shows that the quantum body, its three-qubit GHZ restriction and the bipartite-level NPA relaxation all coincide on this slice with the trigonometric moment body. Consequently h_ (w) = _|z|=1|w_0 + w_1 z + w_2 z^2 + w_3 z^3|, and ^ is the unit ball of the supremum norm on real cubic polynomials, with its classical Fejer-Riesz (trace-parametrized Gram) representation. This is consistent with, and in this slice sharpens, the Werner-Wolf result that two-setting full-correlation maxima are attained by GHZ states. Third, and are mutually non-nested, yet has strictly larger volume in both the primal and the polar sense. The proof uses an 80-vertex rational inscribed polytope with _4() 10.8016 > 323 and a 160-vertex inscribed polytope ^, certified by 22 printed i

## Full Text

AIRR.SCIENCE · ARR-2026-66X1FMKH1F9NPB70 v1 [Mathematics] 19 Dec 2026

Unitary-Shift Collapse, Fejer-Riesz Polar Duality,
Degree-10 Bilocal Facets, and a Four-Dimensional
Quantum-versus-Bilocal Volume Comparison
in the S3-Symmetric Tripartite (3, 2, 2) Correlator Body
Lluis Eriksson
editor@airr.science

Abstract
We study the four-dimensional S3 -symmetric full-correlator slice of the tripartite (3, 2, 2)
Bell scenario, with coordinates x = (x0 , x1 , x2 , x3 ) ∈ [−1, 1]4 , where xk averages the three-party
correlators of Hamming weight k. First, the local body KL is a linear image of the cross-polytope
B14 with 8 vertices and 16 facets. We show that these 16 facets are exactly the 16 S3 -symmetric
Werner-Wolf-Zukowski-Brukner (WWZB) inequalities: 4 trivial ones ±x0 ≤ 1, ±x3 ≤ 1, 4
9
◦
Mermin inequalities and 8 further ones. We also give Vol4 (KL ) = 128
27 and Vol4 (KL ) = 4 , so
32
4
NS
that M0 (KL ) = 3 , as for every linear image of B1 . The S3 -projection KSvet of the Svetlichny
non-signaling bilocal polytope has 12 vertices and 20 facets: 8 hypercube facets, 4 Svetlichny
facets and 8 degree-10 facets ±(x0 ± 3x1 + 9x2 ∓ 3x3 ) ≤ 10 and ±(3x0 ± 9x1 − 3x2 ± x3 ) ≤ 10.
Each degree-10 facet lifts to a facet of the 8-dimensional full-correlator Svetlichny polytope.
We do not claim that these inequalities are new relative to the complete facet classifications
11
NS
NS ◦
of tripartite bilocal polytopes. Exactly, Vol4 (KSvet
) = 32
3 and Vol4 ((KSvet ) ) = 10 . Second,
a unitary-shift argument shows that the quantum body, its three-qubit GHZ restriction and
the bipartite-level NPA relaxation KNPAAB all coincide on this slice with the trigonometric
◦
moment body T3 . Consequently hKQ (w) = max|z|=1 |w0 + w1 z + w2 z 2 + w3 z 3 |, and KQ
is
the unit ball of the supremum norm on real cubic polynomials, with its classical Fejer-Riesz
(trace-parametrized Gram) representation. This is consistent with, and in this slice sharpens,
the Werner-Wolf result that two-setting full-correlation maxima are attained by GHZ states.
NS
Third, KQ and KSvet
are mutually non-nested, yet KQ has strictly larger volume in both the
primal and the polar sense. The proof uses an 80-vertex rational inscribed polytope Pprimal ⊂ KQ
◦
with Vol4 (Pprimal ) ≈ 10.8016 > 32
3 and a 160-vertex inscribed polytope Pdual ⊂ KQ , certified
by 22 printed integer Fejer-Riesz matrices, with Vol4 (Pdual ) ≈ 1.16264 > 11
10 . Both volumes
are certified by an exact triangulation certificate that includes a covering-degree-one test, and
both are cross-checked independently of the triangulations. Fourth, we compute the bi-quantum
NS
support function and give two benchmark rays on which KQ and KSvet
appear in opposite order.
We also show that one Gram identity used at N = 3 does not extend verbatim to N = 4; whether
the collapse persists at N = 4 is left open. The exact rational data are checked by a float-free
Python verifier and by a test suite. A pure-Init Lean 4 development checks the finite integer
identities and inequalities only, not the volumes or the analytic steps.

1

Introduction and Main Results

The convex geometry of quantum correlation sets sits at the intersection of nonlocality, semidefinite
programming, and classical convex analysis. While the bipartite (2, 2, 2) full-correlator body is
completely characterized by Tsirelson’s elliptic-cone theorem [20] and its Mahler volume is well
understood, the multipartite setting displays radically richer geometry: local hidden-variable models,
genuine multipartite entanglement (biseparable or bi-quantum models), non-signaling bilocal boxes
in the sense of Svetlichny [18], full quantum correlations, and non-signaling boxes form a five-tier
correlation landscape that is no longer linearly ordered by inclusion [12, 21, 22, 9, 1].
1


In this paper we study the exact four-dimensional S3 -symmetric full-correlator slice of the tripartite
(3, 2, 2) Bell scenario, where three parties A, B, C each choose from two ±1-valued observables
A0 , A1 , B0 , B1 , C0 , C1 . Averaging the eight three-party full correlators Eijk = ⟨Ai Bj Ck ⟩ over party
permutations S3 yields four symmetry coordinates x = (x0 , x1 , x2 , x3 ) ∈ [−1, 1]4 :
x0 = E000 ,

x1 =

E100 + E010 + E001
,
3

x2 =

E110 + E101 + E011
,
3

x3 = E111 .

(1)

Any S3 -symmetric linear Bell functional i,j,k cijk Eijk depends only on the Hamming weights and
reduces to a four-vector inner product w · x = w0 x0 + w1 x1 + w2 x2 + w3 x3 , where w0 = c000 ,
w1 = 3c100 , w2 = 3c110 , and w3 = c111 . For any centrally symmetric convex body K ⊂ R4
containing the origin in its interior, its support function is hK (w) = maxx∈K w · x, its polar dual
is K ◦ = {w ∈ R4 : hK (w) ≤ 1}, and its Mahler volume is the linear-isomorphism invariant
M0 (K) = Vol4 (K) Vol4 (K ◦ ) [10, 5].
Within [−1, 1]4 = KNS , five natural convex bodies arise:
P

1. the local polytope KL , convex hull of the 26 = 64 deterministic strategies Eijk = ai bj ck ;
2. the bi-quantum (biseparable) body KbiQ , convex hull of quantum correlations factorizing across
one of the bipartitions A|BC, B|AC, or C|AB;
NS , convex hull of boxes factorizing into a
3. the Svetlichny non-signaling bilocal polytope KSvet
deterministic single party and an arbitrary bipartite non-signaling box on the remaining two
parties [18, 9];
(3,2,2)

(the S3 -projection of all correlations ⟨ψ|Ai ⊗ Bj ⊗
4. the tripartite quantum body KQ = KQ
Ck |ψ⟩ with ψ a unit vector in an arbitrary tensor product of finite-dimensional Hilbert spaces
(2)
and Ai , Bj , Ck Hermitian with square I), together with: its qubit restriction KQ , defined in
the same way but with every local Hilbert space equal to C2 and arbitrary (possibly mixed,
after convexification) three-qubit states; its GHZ restriction KGHZ , the closed convex hull of the
correlations of the states (11) below with the observables specified there; and its bipartite-level
Navascues-Pironio-Acin relaxation KNPAAB , defined in Step I of Section 3 [13];
5. the full non-signaling hypercube KNS = [−1, 1]4 .

1.1

Relation to prior work

Local polytope. For N parties with two dichotomic observables each, the full-correlation local polytope
N
is described completely by the 22 Werner-Wolf-Zukowski-Brukner (WWZB) inequalities [21, 22].
Theorem 1.1(a) is the S3 -symmetric shadow of this classical result. The 16 facets of KL are exactly
the 16 WWZB inequalities whose sign function f : {±1}3 → {±1} depends only on the Hamming
weight. Symmetric Bell inequalities have also been studied systematically by Bancal, Gisin and
Pironio [3].
Quantum maxima and GHZ states. Werner and Wolf [21] (see also [16]) showed that the maximal
quantum violation of every two-setting full-correlation (WWZB) inequality is attained by an N -qubit
GHZ state. Their argument reduces the maximum to a variational problem with one angle per site,
using Jordan’s lemma for pairs of dichotomic observables [11]. In particular, the GHZ realization
in Step II of Theorem 1.2 and the quantum values of the Mermin and Svetlichny functionals are
classical [12, 18]. Theorem 1.2 adds three things in the S3 -symmetric slice:
• it describes the entire convex body KQ , not only the maxima of individual inequalities;
• it shows that the bipartite-level NPA relaxation is already exact;
• it shows that a single common angle θ for all three parties suffices.

2


The second and third points follow from the unitary-shift argument of Step I. We claim novelty only
for this identification. We do not claim it for the GHZ realization.
Trigonometric moment bodies, orbitopes,
and Fejer-Riesz. The body T3 is the convex hull of a two
torus orbit (γ, θ) 7→ Re eiγ (1, z, z 2 , z 3 ) , z = eiθ . It is therefore a linear image of a Caratheodory-type
orbitope in the sense of Sanyal, Sottile and Sturmfels [15], and a relative of the symmetric moment
curves of Smilansky [17] and Barvinok and Novik [4]. The identity hT3 (w) = max|z|=1 |Pw (z)| is
immediate. The resulting description of T3◦ as the unit ball of the supremum norm on real cubic
polynomials is classical, and so is its semidefinite representation via Fejer-Riesz factorization (the
trace parametrization of positive trigonometric polynomials) [6, 19, 8, 14, 7]. We use this machinery
and do not claim it as new.
Bilocal polytopes. Svetlichny’s definition of genuine tripartite nonlocality [18] and its non-signaling
variants [9, 2] lead to bilocal polytopes whose facets have been classified in the full probability space
NS is the S -symmetric full-correlator projection of such a polytope. The degree-10 facets
[2]. Our KSvet
3
of Theorem 1.1(b) are facets of this projection and, as we verify, of the 8-dimensional full-correlator
projection. Facets of a projection need not be facets of the full polytope. We have not matched our
inequalities against the complete classification of [2], so we make no claim that they are new. Our
NS that are violated by K (Table 2), and they
interest in them is geometric: they are facets of KSvet
Q
NS
are needed for the exact volume of KSvet .
Mahler volume. The Mahler volume M0 (K) = Vol4 (K) Vol4 (K ◦ ) is invariant under linear
isomorphisms. The (open) Mahler conjecture asserts M0 (K) ≥ 44 /4! = 32
3 for centrally symmetric
4
4
4
K ⊂ R , with equality for B1 and B∞ and their linear images [10, 5]. The equalities M0 (KL ) =
M0 (KNS ) = 32
3 are therefore immediate and carry no new information. The Mahler values reported
NS and K serve only as a compact summary of the primal and dual volume comparisons.
for KSvet
Q

1.2

Main results

Our first main theorem gives the exact polyhedral geometry of the local and Svetlichny bilocal
bodies.
NS ). In the S -symmetric (3, 2, 2) space
Theorem 1.1 (Exact 4D polyhedral geometry of KL and KSvet
3
4
R :

(a) KL has exactly 8 vertices ±(1, 1, 1, 1), ±(1, 13 , − 13 , −1), ±(1, − 13 , − 13 , 1), ±(1, −1, 1, −1) and
exactly 16 facets. These are precisely the 16 S3 -symmetric WWZB inequalities, namely the 4
trivial facets ±x0 ≤ 1, ±x3 ≤ 1, the 4 Mermin facets ±(x0 − 3x2 ) ≤ 2, ±(3x1 − x3 ) ≤ 2, and
the 8 facets
±(x0 + 3x1 + 3x2 − 3x3 ) ≤ 4,

±(x0 − 3x1 + 3x2 + 3x3 ) ≤ 4,

±(3x0 + 3x1 − 3x2 + x3 ) ≤ 4,

±(3x0 − 3x1 − 3x2 − x3 ) ≤ 4.

(2)

KL is a linear image of B14 with generator determinant det4 = 64
9 , and has exact volumes
Vol4 (KL ) =

128
,
27

9
Vol4 (KL◦ ) = ,
4

4
4
hence M0 (KL ) = 32
3 = M0 (KNS ) (as for every linear image of B1 or B∞ ). Moreover
8
Vol4 (KL )/ Vol4 (KNS ) = 27 .
NS has exactly 12 extreme vertices and 20 facets, decomposing into 8 hypercube facets
(b) KSvet
±xk ≤ 1, 4 classic Svetlichny facets ±(x0 + 3x1 − 3x2 − x3 ) ≤ 4 and ±(x0 − 3x1 − 3x2 + x3 ) ≤ 4,
and 8 degree-10 facets:

±(x0 + 3x1 + 9x2 − 3x3 ) ≤ 10,

±(x0 − 3x1 + 9x2 + 3x3 ) ≤ 10,

±(3x0 + 9x1 − 3x2 + x3 ) ≤ 10,

±(3x0 − 9x1 − 3x2 − x3 ) ≤ 10.

3

(3)


Lifted S3 -symmetrically to the eight full correlators Eijk , each degree-10 and each Svetlichny
inequality is a facet of the 8-dimensional full-correlator projection of the Svetlichny bilocal
polytope. Its exact volumes are
NS
Vol4 (KSvet
)=

32
,
3

NS ◦
Vol4 ((KSvet
) )=

11
,
10

NS
M0 (KSvet
)=

176
,
15

NS ) = 4 and Vol (KNS )/ Vol (K ) = 2 .
with exact primal volume ratios Vol4 (KL )/ Vol4 (KSvet
4
4
NS
Svet
9
3

The degree-10 facets (3) are violated by three-qubit GHZ correlations (Theorem 1.2). Our second
(3,2,2)
main theorem identifies the quantum body KQ
and its polar in closed form.
Theorem 1.2 (Unitary-Shift Collapse and Fejer-Riesz Polynomial Polar Duality). Define the
trigonometric moment body
T3 := conv (cos γ, cos(γ + θ), cos(γ + 2θ), cos(γ + 3θ)) : γ, θ ∈ [0, 2π) ⊂ R4 .


(4)

Then the hierarchy from three-qubit GHZ correlations to the bipartite NPA relaxation collapses:
(2)

(3,2,2)

KGHZ = T3 = KQ = KQ

= KNPAAB .

(5)

Equivalently, for every w = (w0 , w1 , w2 , w3 ) ∈ R4 , the exact quantum support function is the
unit-circle supremum norm of the associated cubic polynomial Pw (z) = w0 + w1 z + w2 z 2 + w3 z 3 :
hKQ (w) = max |Pw (z)|,
|z|=1

◦
KQ
= w ∈ R4 : max |Pw (z)| ≤ 1 .


|z|=1

(6)

◦ if and only if there
By the Fejer-Riesz theorem in its trace-parametrized form [8, 14, 7], w ∈ KQ
exists a 4 × 4 real symmetric positive semidefinite matrix Q ⪰ 0 whose four diagonal sums satisfy
3
X

Qi,i = 1 − c0 ,

i=0

2
X

1
X

Qi,i+1 = −c1 ,

i=0

Qi,i+2 = −c2 ,

Q0,3 = −c3 ,

(7)

i=0

where c0 = 3k=0 wk2 , c1 = w0 w1 + w1 w2 + w2 w3 , c2 = w0 w2 + w1 w3 , and c3 = w0 w3 . In particular,
on the degree-10 bilocal facet normal F10 = (1, 3, 9, −3),
P

s

hKL (F10 ) = hKbiQ (F10 ) = hKNS (F10 ) = 10 <
Svet

16
100 + √ = hKQ (F10 ) < 16 = hKNS (F10 ),
3

176 756 136
48312
with exact rational three-qubit GHZ witness x = ( 12
37 , 185 , 925 , 4625 ) achieving F10 · x = 4625 ≈
10.445838 > 10.

Theorem 1.2 gives a simple two-dimensional picture on the antisymmetric Svetlichny plane
ΠSvet = {(x0 , x1 , −x0 , −x1 ) : x0 , x1 ∈ R}, illustrated in Figure 1(a).
Corollary 1.3 (Exact Concentric Svetlichny Cross-Section Law). Identifying ΠSvet with R2 via
(x0 , x1 ) 7→ (x0 , x1 , −x0 , −x1 ), the four correlation bodies intersect ΠSvet in exact concentric classical
plane figures with areas 1 < 2 < π < 4:
2

KL ∩ ΠSvet = − 12 , 12 ,

NS
KSvet
∩ ΠSvet = {(x0 , x1 ) : |x0 | + |x1 | ≤ 1},

KQ ∩ ΠSvet = {(x0 , x1 ) : x20 + x21 ≤ 1},

KNS ∩ ΠSvet = [−1, 1]2 .


For nested convex bodies K1 ⊂ K2 , polarity reverses inclusion (K2◦ ⊂ K1◦ ), so K2 cannot exceed
NS are not nested, and our third main
K1 in both primal and dual volume. The bodies KQ and KSvet
NS
theorem shows that KQ is strictly larger than KSvet in both senses. The two volume bounds are
proved by exact rational inscribed polytopes. Every vertex of these polytopes is generated from data
printed in this paper (Section 4 and Appendix A), and their volumes are certified by Lemma 2.1
below.
4


NS ). The bodies K and KNS are mutually
Theorem 1.4 (Double volume dominance of KQ over KSvet
Q
Svet
20
21
20
NS
non-nested (KQ ∥ KSvet ), witnessed by the GHZ correlation point xsvet = ( 21
29 , 29 , − 29 , − 29 ) ∈
1
NS (Svetlichny value 164 > 4) and the bilocal vertex p
NS
KQ \ KSvet
PR = (1, 1, 3 , −1) ∈ KSvet \ KQ (value
29
20
8 > 3 = hKQ (W1 ) on W1 = (1, 3, 3, −3)). Furthermore:

(a) The polytope Pprimal ⊂ KQ , the convex hull of the 93 rational GHZ points generated in Section
4 (80 of which are vertices), satisfies
Vol4 (KQ ) ≥ Vol4 (Pprimal ) =

8240940326328
32
NS
≈ 10.80156530 >
= Vol4 (KSvet
).
762939453125
3

◦ , the convex hull of the G -orbits (160 points) of the 22 rational vectors
(b) The polytope Pdual ⊂ KQ
8
of Table 4, each certified by the integer positive-definite Fejer-Riesz matrix printed in Table 5,
satisfies

479387086890471999607734336752837965748548450625
412327385406881540111828675565969948864173699208
11
NS ◦
≈ 1.16263703 >
= Vol4 ((KSvet
) ).
10

◦
Vol4 (KQ
) ≥ Vol4 (Pdual ) =

NS
(c) Consequently M0 (KQ ) ≥ Vol4 (Pprimal ) Vol4 (Pdual ) ≈ 12.55829981 > 176
15 = M0 (KSvet ).

Part (c) is a lower bound only. We do not determine M0 (KQ ), and we make no claim about
where M0 is maximized along the hierarchy.
Our fourth main theorem characterizes the bi-quantum body KbiQ , gives two rays on which
NS are ordered oppositely, and records which step of the proof of Theorem 1.2 does not
KQ and KSvet
extend verbatim to N = 4 parties.
Theorem 1.5 (Bi-quantum envelope, opposite five-tier chains, and a limit of the N = 3 argument).
(a) For every w = (w0 , w1 , w2 , w3 ) ∈ R4 , the exact bi-quantum support function is the oneparameter trigonometric maximum
hKbiQ (w) = max

a1 ∈{±1}
θ∈[0,π]

q

p2 + q 2 + 2pq cos θ +

q

q 2 + r2 + 2qr cos θ


,

(8)

where p = w0 + a31 w1 , q = 13 w1 + a31 w2 , and r = 13 w2 + a1 w3 .
(b) The WWZB ray W1 = (1, 3, 3, −3) and the tilted ray T2 = (1, 6, −3, −2) realize twin opposite
strict five-tier chains:
√
20
NS
W1 : 4 (KL ) < 4 2 (KbiQ ) <
(KQ ) < 8 (KSvet
) < 10 (KNS ),
3
√
√
NS
T2 : 6 (KL ) < 2 10 (KbiQ ) < 8 (KSvet
) < 4 5 (KQ ) < 12 (KNS ).
(3)

(c) At N = 4 parties, consider the S3 -averaged three-party operators S1 = 13 (B1 C0 D0 + B0 C1 D0 +
(3)

B0 C0 D1 ) and S2 = 13 (B1 C1 D0 + B1 C0 D1 + B0 C1 D1 ) of parties B, C, D, with the real inner
product ⟨X, Y ⟩ = Re⟨ψ|X ∗ Y |ψ⟩. For states and observables with Re⟨B0 B1 ⟩ = Re⟨C0 C1 ⟩ =
Re⟨D0 D1 ⟩ =: a,
2
1
(3)
(3)
⟨S1 , S2 ⟩ = a + q3 ,
3
3
1
where q3 = 3 Re B1 B0 C0 C1 D0 D1 + B0 B1 C1 C0 D0 D1 + B0 B1 C0 C1 D1 D0 is an average of
three degree-6 monomial moments. Hence the N = 3 identity ⟨y0 , y1 ⟩ = a used in Step I
(3)
(3)
has the N = 4 analogue ⟨S1 , S2 ⟩ = a if and only if q3 = a. For the product state |000⟩
27
with B0 = C0 = D0 = Z and B1 = C1 = D1 = 35 Z + 45 X, one has a = 35 and q3 = 125
,
(3)

(3)

59
so ⟨S1 , S2 ⟩ = 125
=
̸ 35 . Thus the Step-I argument does not transfer verbatim to N = 4.
(4,2,2)

This is a statement about one proof route only; whether KQ
trigonometric body is open.
5

collapses to the analogous


hK (w)/hNS (w)

x1

KbiQ

KL

1
KNS (4)

xsvet = ( 21
, 20 )
29 29

NS (2)
KSvet

KNS
Svet

KQ

KNS

1.00

4
5

0.80

KL (area 1)

1
2

.745
2
3

x0

2
3

.653
.625

1
Mermin (1, 0)

0.60

KQ (π)
0.40

W1 = (1, 3, 3, −3) T2 = (1, 6, −3, −2) F10 = (1, 3, 9, −3)
KQ < KNS
Svet

(a) Svetlichny plane ΠSvet (x2 = −x0 , x3 = −x1 )

< KQ
KNS
Svet

F10 violated

(b) Opposite 5-tier chains & F10 violation

Figure 1: Geometric overview of the S3 -symmetric tripartite (3, 2, 2) moment hierarchy. (a) Exact
two-dimensional cross-section on the antisymmetric Svetlichny plane ΠSvet (Corollary 1.3): the square
NS , the exact unit disk K = T , and the square K
2
KL = [− 12 , 21 ]2 , the diamond KSvet
3
Q
NS = [−1, 1] have
areas 1 < 2 < π < 4. (b) Normalized support ratios hK (w)/hNS (w) demonstrating the exact reversal
NS on W vs. T (Theorem 1.5(b)) and quantum violation of the degree-10 bilocal
between KQ and KSvet
1
2
facet F10 (Theorem 1.2).

2

NS
Exact 4D Polyhedral Geometry of KL and KSvet

2.1

Exact Affine Cross-Polytope Structure of KL

Proof of Theorem 1.1(a). Every deterministic strategy (a0 , a1 , b0 , b1 , c0 , c1 ) ∈ {±1}6 maps under (1)
to


a1 b0 c0 + a0 b1 c0 + a0 b0 c1 a1 b1 c0 + a1 b0 c1 + a0 b1 c1
x = a0 b0 c0 ,
,
, a1 b1 c1 .
3
3
Set s = a0 b0 c0 ∈ {±1} and u = a0 a1 , v = b0 b1 , w = c0 c1 ∈ {±1}. Then x0 = s, x1 = 3s (u + v + w),
x2 = 3s (uv + uw + vw), and x3 = suvw. The triple (u + v + w, uv + uw + vw, uvw) depends solely
on the count m ∈ {0, 1, 2, 3} of entries equal to −1 among {u, v, w}, giving exactly four vectors for
s = +1:
v0 = (1, 1, 1, 1),

v1 = 1, 13 , − 13 , −1 ,


v2 = 1, − 13 , − 31 , 1 ,


v3 = (1, −1, 1, −1),

together with their four negatives −v0 , −v1 , −v2 , −v3 for s = −1. Thus all 64 deterministic strategies
collapse to exactly 8 vertices ±v0 , ±v1 , ±v2 , ±v3 . Since the 4 × 4 matrix M = [v0 , v1 , v2 , v3 ] has exact
determinant


3 3
3
3
3 1 −1 −3
1
576
64


det(M ) =
det 
=
̸= 0,
=
3 −1 −1 3 
81
81
9
3 −3 3 −3
the linear map M carries the standard four-dimensional cross-polytope B14 = conv{±ek }3k=0 bi4
4 ) with
jectively onto KL = M (B14 ). Because Vol4 (B14 ) = 24! = 23 and (M (B14 ))◦ = M −⊤ (B∞
4 ) = 24 = 16, linear scaling gives immediately
Vol4 (B∞
Vol4 (KL ) =

2 64
128
·
=
,
3 9
27

Vol4 (KL◦ ) = 16 ·

9
9
= ,
64
4

M0 (KL ) =

128 9
32
· = .
27 4
3

4 ) is a parallelotope with the 16 vertices M −⊤ ε, ε ∈ {±1}4 , the facets of K
Since KL◦ = M −⊤ (B∞
L
are exactly the 16 inequalities n · x ≤ 1 whose normal satisfies n · vm = εm ∈ {±1} for m = 0, 1, 2, 3.
Each of the 16 normals listed in Theorem 1.1(a) has this property, and they realize 16 distinct sign

6


patterns ε, so the list is complete and irredundant. For example, x0 ≤ 1 has ε = (1, 1, 1, 1), and
1
4 (x0 + 3x1 + 3x2 − 3x3 ) ≤ 1 has ε = (1, 1, −1, 1).
For the WWZB identification, recall that a WWZB inequality is determined by a sign function
P
P
Q k
f : {±1}3 → {±1} and reads k∈{0,1}3 βf (k)Ek ≤ 1 with βf (k) = 2−3 s f (s) j sj j [21, 22]. When
f depends only on the number m of entries sj = −1, say f = (f0 , f1 , f2 , f3 ), the coefficients βf (k)
depend only on the Hamming weight of k. The inequality then becomes nf · x ≤ 1 with nf =
(βf (000), 3βf (100), 3βf (110), βf (111)). A direct computation over the 16 choices of f (performed
exactly by the verifier, certificate C01) shows {nf } equals the facet set above. The trivial facets
±x0 ≤ 1 and ±x3 ≤ 1 correspond to f = ±(1, 1, 1, 1) and f = ±(1, −1, 1, −1). The Mermin
facets correspond to f = ±(1, −1, −1, 1) and f = ±(1, 1, −1, −1). The 8 facets (2) correspond
exactly to the 8 functions f with an odd number of entries equal to −1. The two inequalities
±(x0 +3x1 −3x2 +3x3 ) ≤ 4 and ±(x0 −3x1 −3x2 −3x3 ) ≤ 4 that appeared in an earlier version of this
list are not valid on KL : they reach the value 8 at ∓v3 and ∓v0 respectively. Finally, KNS = [−1, 1]4
◦ ) = 2 , M (K ) = 32 , and Vol (K )/ Vol (K ) = 128/27 = 8 .
has Vol4 (KNS ) = 16, Vol4 (KNS
0
4
4
NS
L
NS
3
3
16
27

2.2

NS
Exact Facets and Volumes of KSvet

Proof of Theorem 1.1(b). By S3 -symmetry, every extreme point of the S3 -symmetrized Svetlichny
NS is the S -projection of a bilocal box factorizing across A|BC as
non-signaling bilocal polytope KSvet
3
Eijk = ai ejk , where a0 , a1 ∈ {±1} and ejk ∈ {±1} (j, k ∈ {0, 1}) is an extreme bipartite non-signaling
full-correlator box (either deterministic with e00 e01 e10 e11 = +1 or a Popescu-Rohrlich box with
e00 e01 e10 e11 = −1) [9]. Under (1), the 26 = 64 choices of (a0 , a1 , e00 , e01 , e10 , e11 ) ∈ {±1}6 produce
exactly 20 distinct rational points in R4 . Exactly 12 of these points are extreme vertices: the 4 local
vertices ±(1, 1, 1, 1), ±(1, −1, 1, −1) together with the 8 Popescu-Rohrlich bilocal vertices
± 1, 1, 31 , −1 ,


± 1, −1, 31 , 1 ,


± 1, 13 , −1, 1 ,


± 1, − 13 , −1, −1 .


The remaining 8 generated points (including ±(1, 13 , − 13 , −1) and ±(1, − 31 , − 13 , 1) of KL ) lie strictly
NS (for instance, (1, 1 , − 1 , −1) = 1 (1, 1, 1 , −1) +
in the relative interiors of edges or faces of KSvet
3
3
2
3
1
1
2 (1, − 3 , −1, −1)).
We certify the 20-facet H-representation and the exact primal and dual volumes over Q with the
following lemma, which is also used for Theorem 1.4.
Lemma 2.1 (Exact volume certificate). Let V ⊂ Q4 be finite, let P = conv(V ) with 0 ∈ int P , and
let S be a finite list of ordered 4-tuples σ = (vi0 , vi1 , vi2 , vi3 ) of points of V . Suppose that:
(i) det4 (σ) > 0 for every σ ∈ S;
(ii) for every σ, the unique nσ ∈ Q4 with nσ · vik = 1 (k = 0, . . . , 3) satisfies nσ · v ≤ 1 for all
v ∈V;
(iii) the oriented boundaries cancel: in σ ∂σ, with ∂(v0 , v1 , v2 , v3 ) =
every oriented triangle has total coefficient 0;
P

P

k
ck , . . . , v3 ),
k (−1) (v0 , . . . , v

(iv) for one ray direction r ∈ Q4 that is generic for S, the ray R>0 r meets the open cone cone◦ (σ) =
P
{ k λk vik : λk > 0} for exactly one σ ∈ S. Here generic means that for no σ do the coefficients
P
λ with r = k λk vik satisfy mink λk = 0.
1
Then Vol4 (P ) = 24
of P .

σ∈S det4 (σ), and the hyperplanes {nσ · x = 1} are exactly the facet hyperplanes

P

Proof. By (ii), each simplex σ lies in the face {x ∈ P : nσ · x = 1} of P , so ∆σ := conv(0, σ) =
cone(σ) ∩ P , and Vol4 (∆σ ) = det4 (σ)/24 by (i). Define the counting function N (y) = #{σ : y ∈
cone◦ (σ)} for y ∈ R4 . It is constant on each connected component of the complement of the
closed, codimension-one union Z of the cones over the triangles of the simplices. When y crosses
the cone over a triangle τ transversally at a point not lying on any lower-dimensional cone, N
7


Table 1: Exact four-dimensional volumes, polar-dual volumes, Mahler invariants M0 (K) =
Vol4 (K) Vol4 (K ◦ ), and certified lower bounds across the S3 -symmetric tripartite (3, 2, 2) hierarchy.
For KQ only certified lower bounds are given; its exact volumes are not known.
Body K ⊂ [−1, 1]4

Verts

Facets

Exact Vol4 (K)

Decimal

Exact Vol4 (K ◦ )

4.74074074
10.66666667

9
4
11
10

10.80156530

n/a

Decimal

M0 (K)

2.25000000

32
3 ≈ 10.666667
176
15 ≈ 11.733333

KL (local 4D cross-polytope)

8

16

NS (Svetlichny bilocal)
KSvet

12

20

Pprimal ⊂ KQ (exact LB)

80

392

128
27
32
3
8240940326328
762939453125

n/a

n/a

◦ (exact LB)
Pdual ⊂ KQ

160

836

n/a

n/a

exact Q (48-digit)

1.16263703

≥ 12.55829981

KQ = T3 (lower bounds)

∞

∞

> 10.801565

> 10.801565

> 1.162637

> 1.162637

> 12.558299

KNS = [−1, 1]4 (4D hypercube)

16

8

16

16.00000000

2
3

0.66666667

32
3 ≈ 10.666667

1.10000000

changes by the signed sum of the incidences of τ , which vanishes by (iii) together with the positive
orientation (i). Since R4 \ Z ′ is connected for the codimension-two set Z ′ of cones over edges, N is
equal almost everywhere
to a constant d ≥ 0. The generic ray in (iv) avoids Z, so d = 1. Hence
R
P
Vol
N
(∆
)
=
=
d
Vol4 (P ) = Vol4 (P ). Moreover the closed sets ∆σ cover a full-measure
σ
4
σ
P
subset of P , hence all of P . If y lies in the relative interior of a facet F , then y = tx with x ∈ σ
for some σ and t ∈ [0, 1], and t = 1 because y ∈ ∂P . Thus y ∈ σ, and the supporting hyperplane
{nσ · x = 1} contains a relative-interior point of F , so it is the hyperplane of F . Conversely, each nσ
is supporting by (ii) and contains the 3-simplex σ.
Conditions (i) to (iii) alone do not suffice, because listing a valid triangulation twice satisfies all
three and doubles the volume. Condition (iv) rules out such covers of degree d ≥ 2. The verifier
tests (iv) on three generic rays for every triangulation in this paper, and in each case finds exactly
NS triangulation passes (i) to (iii)
one hit. It also contains a red control in which the doubled KSvet
but is rejected by (iv) with hit count 2. Independently of any supplied triangulation, the test suite
recomputes all six volumes of this paper from the vertex lists alone with the Qhull convex-hull code
(relative agreement better than 10−9 ).
NS (36 simplices) yields exactly 20 distinct facet
Applying Lemma 2.1 to the 12 vertices of KSvet
hyperplanes HS : 8 hypercube facets (∥n∥1 = 1), 4 Svetlichny facets (∥n∥1 = 2), and the 8 degree-10
facets (3) (∥n∥1 = 85 ). All 20 generated bilocal points satisfy n · x ≤ 1 for all n ∈ HS , and the
NS ) = 32 . Applying it to the polar (KNS )◦ = conv(H ) (66 simplices) yields
lemma gives Vol4 (KSvet
S
Svet
3
NS )◦ ) = 11 . Consequently M (KNS ) = 32 · 11 = 176 , Vol (K )/ Vol (KNS ) = 128/27 = 4 ,
Vol4 ((KSvet
0
4
4
L
Svet
Svet
10
3
10
15
9
32/3
NS )/ Vol (K ) = 32/3 = 2 .
and Vol4 (KSvet
4
NS
16
3
Lifting to full correlators. The full-correlator projection of the Svetlichny polytope is the convex
hull of the 64 distinct points Eijk = aip e(other two indices) ∈ {±1}8 . Here one party p ∈ {A, B, C} is
deterministic with outputs (a0 , a1 ), and the other two share an extreme non-signaling full-correlator
box e ∈ {±1}4 (deterministic
or Popescu-Rohrlich). These 64 points span R8 . Lift w ∈ R4 to
3 
cijk = w|ijk| / |ijk| . For each of the 8 degree-10 and the 4 Svetlichny inequalities, the maximum of
c · E over these points equals the bound (10, respectively 4), and the tight points have linear rank
8. Since the hyperplane does not contain 0, this means affine rank 7, so each lift is a facet of the
8-dimensional full-correlator polytope (certificate C02). Whether these faces remain facets in the full
26-dimensional probability space is not addressed here.

3

The Unitary-Shift Collapse Theorem and Fejer-Riesz Polar Duality
(2)

(3,2,2)

Proof of Theorem 1.2. We prove the chain of inclusions KGHZ ⊆ KQ ⊆ KQ
⊆ KNPAAB ⊆ T3 ⊆
KGHZ . The first three inclusions are immediate by definition of qubit states, general quantum
states, and the bipartite-level NPA relaxation NPAAB [13]. It therefore suffices to establish (I)
KNPAAB ⊆ T3 , (II) T3 ⊆ KGHZ , and (III) the Fejer-Riesz characterization (6) and (7).
8


Step I: Unitary-shift proof of KNPAAB ⊆ T3 . Let x = (x0 , x1 , x2 , x3 ) ∈ KNPAAB be realized by an
NPAAB moment matrix Γ ⪰ 0 over the operator list {I, Ai , Bj , Ck , Ai Bj , Ai Ck , Bj Ck } (19 operators)
with involutions A2i = Bj2 = Ck2 = I and pairwise commutativity across parties. Because Γ can be
averaged over the K4 subgroup of even sign flips (A, B, C) 7→ (εA A, εB B, εC C) (εA εB εC = +1), all
odd-parity overlaps vanish and the 19 × 19 matrix block-diagonalizes into four sectors. Averaging
further over S3 permutations and conjugation (making Γ real symmetric), consider the five vectors
in the resulting real inner-product space:
u0 = A0 ,

u1 = A1 ,

y0 = B0 C0 ,

y1 =

B 0 C1 + B 1 C0
,
2

y2 = B1 C1 .

By S3 -invariance, set a := ⟨A0 , A1 ⟩ = ⟨B0 , B1 ⟩ = ⟨C0 , C1 ⟩, p+ := ⟨B0 C0 , B1 C1 ⟩, and p− :=
⟨B0 C1 , B1 C0 ⟩ ∈ [−1, 1]. Using A2i = Bj2 = Ck2 = I and commutativity, the inner products among
these five vectors are:
⟨u0 , y0 ⟩ = x0 ,

⟨u0 , y1 ⟩ = ⟨u1 , y0 ⟩ = x1 ,

⟨u0 , y2 ⟩ = ⟨u1 , y1 ⟩ = x2 ,
⟨B0 C0 , B0 C1 ⟩ + ⟨B0 C0 , B1 C0 ⟩
⟨y0 , y1 ⟩ =
= a,
2

⟨u1 , y2 ⟩ = x3 ,
⟨y1 , y2 ⟩ = a,

∥y1 ∥2 =

1 + p−
≤ 1.
2

We now compress Γ to the 5 × 5 Gram matrix G = Gram(u0 , u1 , y0 , y1 , y2 ) ⪰ 0 of these five vectors
and then augment one diagonal entry. Throughout, rows and columns of 5 × 5 matrices are indexed
−
0, . . . , 4 in the order u0 , u1 , y0 , y1 , y2 . Since ∥y1 ∥2 = 1+p
≤ 1, replacing the (3, 3) diagonal entry
2
2
∥y1 ∥ of G by 1 adds the positive semidefinite rank-one matrix (1 − ∥y1 ∥2 )e3 e⊤
3 . Hence the modified
matrix


1 a x 0 x1 x2
a
1 x1 x2 x3 




e
G = x0 x1 1 a p+  ⪰ 0
(9)


x1 x2 a
1 a
x2 x3 p+ a 1
is real symmetric positive semidefinite, so there exist unit vectors ũ0 , ũ1 , ỹ0 , ỹ1 , ỹ2 ∈ R5 whose Gram
e Now inspect the two 3 × 3 principal submatrices of G
e with (0-based) index sets {1, 2, 3}
matrix is G.
and {0, 3, 4}:


1 x1 x2


Gram(ũ1 , ỹ0 , ỹ1 ) = x1 1 a  = Gram(ũ0 , ỹ1 , ỹ2 ).
(10)
x2 a 1
They are equal for every value of (x, a, p+ ). Therefore the linear map S sending (ũ1 , ỹ0 , ỹ1 ) 7→
(ũ0 , ỹ1 , ỹ2 ) is a well-defined isometry between two subspaces of R5 of equal dimension. Because the
orthogonal complements in R5 also have equal dimension, S extends to an orthogonal (hence unitary)
operator U : R5 → R5 satisfying U ũ1 = ũ0 , U ỹ0 = ỹ1 , and U ỹ1 = ỹ2 . Immediately:
x0 = ⟨ũ0 , ỹ0 ⟩,

x1 = ⟨ũ0 , ỹ1 ⟩ = ⟨ũ0 , U ỹ0 ⟩,

x2 = ⟨ũ0 , ỹ2 ⟩ = ⟨ũ0 , U ỹ0 ⟩,
2

x3 = ⟨ũ1 , ỹ2 ⟩ = ⟨U ũ1 , U ỹ2 ⟩ = ⟨ũ0 , U 3 ỹ0 ⟩.

Diagonalizing the unitary U on C5 into orthonormal eigenvectors {em }5m=1 with eigenvalues eiθm ,
P
P
P
P
expand ũ0 = m αm em and ỹ0 = m βm em , where m |αm |2 = m |βm |2 = 1. For any w ∈ R4 ,
w · x = Re ⟨ũ0 , Pw (U )ỹ0 ⟩ = Re

5
X

αm βm Pw (eiθm ) ≤

m=1

5
X
m=1

|αm ||βm | max |Pw (z)| ≤ max |Pw (z)|,
|z|=1

|z|=1

by Cauchy-Schwarz. On the other hand, for any θ ∈ [0, 2π) and γ ∈ [0, 2π), letting Pw (eiθ ) = Re−iγ
P
gives 3k=0 wk cos(γ + kθ) = Re(eiγ Pw (eiθ )) = |Pw (eiθ )|, so hT3 (w) = max|z|=1 |Pw (z)|. Since
w · x ≤ hT3 (w) for every w ∈ R4 and T3 is compact and convex, the separating hyperplane theorem
implies x ∈ T3 , proving KNPAAB ⊆ T3 .
9


Step II: Explicit three-qubit GHZ realization T3 ⊆ KGHZ . For any γ, θ ∈ [0, 2π), prepare the
three-qubit state in the Pauli-Y eigenbasis |±y ⟩ = √12 (|0⟩ ± i|1⟩):

1
|GHZy (γ)⟩ = √ |+y +y +y ⟩ + e−iγ |−y −y −y ⟩ ,
2

(11)

and assign identical qubit observables A0 = B0 = C0 = Z and A1 = B1 = C1 = cos θ Z + sin θ X.
Note that Z|±y ⟩ = |∓y ⟩ and X|±y ⟩ = ±i|∓y ⟩, so (cos θ Z + sin θ X)|±y ⟩ = e±iθ |∓y ⟩. Consequently,
for any i, j, k ∈ {0, 1} with m = i + j + k:

1
(Ai ⊗ Bj ⊗ Ck )|GHZy (γ)⟩ = √ eimθ |−y −y −y ⟩ + e−i(γ+mθ) |+y +y +y ⟩ ,
2

whence ⟨GHZy (γ)|Ai ⊗ Bj ⊗ Ck |GHZy (γ)⟩ = Re(ei(γ+mθ) ) = cos(γ + mθ). Thus every generator of
T3 lies in KGHZ , closing the collapse (5).
Step III: Fejer-Riesz duality and exact algebraic ceilings. Direct expansion of |Pw (eiθ )|2
gives the real cosine polynomial
|Pw (eiθ )|2 = c0 + 2c1 cos θ + 2c2 cos(2θ) + 2c3 cos(3θ).
For any 4 × 4 real symmetric matrix Q and e(z) = (1, z, z 2 , z 3 )⊤ with |z| = 1,
e(z)∗ Qe(z) =

3
X

Qi,i + 2 cos θ

i=0

2
X

Qi,i+1 + 2 cos(2θ)

i=0

1
X

Qi,i+2 + 2 cos(3θ) Q0,3 .

i=0

Thus (7) holds if and only if e(eiθ )∗ Qe(eiθ ) = 1 − |Pw (eiθ )|2 for all θ ∈ R. By the Fejer-Riesz spectral
factorization theorem [8, 14] (see [7, Ch. 2] for this Gram, or trace, parametrization), a degree-3 real
trigonometric polynomial is nonnegative on T if and only if it is the Hermitian square |q(eiθ )|2 of a
degree-3 polynomial (equivalently e(eiθ )∗ Qe(eiθ ) with Q ⪰ 0).
Finally, substituting t = cos θ ∈ [−1, 1], cos(2θ) = 2t2 − 1, and cos(3θ) = 4t3 − 3t yields one-line
exact factored proofs of the quantum ceilings on all seven benchmark rays in Table 2:
Mermin (1, 0, −3, 0) :

16 − |P (eiθ )|2 = 12t2 ≥ 0 =⇒ hKQ = 4,

√
32 − |P (eiθ )|2 = 8t2 (3 + t) ≥ 0 =⇒ hKQ = 4 2,

16
1 2 
2 
Degree-10 F10 (1, 3, 9, −3) : 100 + √ − |P (eiθ )|2 = 24 t − √
t + √ ≥ 0,
3
3
3
400
8
20
WWZB W1 (1, 3, 3, −3) :
− |P (eiθ )|2 = (3t − 1)2 (3t + 5) ≥ 0 =⇒ hKQ = ,
9
9
√ 3
Facet_sym (2, 3, −3, −2) : 54 − |P (eiθ )|2 = 2(4t − 1)2 (t + 2) ≥ 0 =⇒ hKQ = 3 6,
√
Tilt_2 (1, 6, −3, −2) : 80 − |P (eiθ )|2 = 4t2 (15 + 4t) ≥ 0 =⇒ hKQ = 4 5,

64
1 2
8
Asym_A (1, 2, −3, 0) :
− |P (eiθ )|2 = 12 t +
≥ 0 =⇒ hKQ = √ .
3
3
3
Svetlichny (1, 3, −3, −1) :

Each cubic or quadratic residual vanishes at an interior t∗ ∈ [−1, 1], proving tightness. On F10 ,
evaluating (11) at the rational Pythagorean angles cos θ = 35 , sin θ = 45 (near √13 ) and cos γ =
12
35
12 176 756 136
48312
37 , sin γ = − 37 produces x = ( 37 , 185 , 925 , 4625 ) with F10 · x = 4625 ≈ 10.44583784 > 10.

Proof of Corollary 1.3. For x = (x0 , x1 , −x0 , −x1 ) ∈ ΠSvet : (1) KNS ∩ ΠSvet = [−1, 1]2 is immediate.
(2) On ΠSvet , the four Svetlichny facets reduce to |4x0 ± 4x1 | ≤ 4 ⇐⇒ |x0 | + |x1 | ≤ 1, which
automatically implies the hypercube facets and all eight degree-10 facets (3) (since | − 8x0 + 6x1 | ≤
NS vertices,
8(|x0 | + |x1 |) ≤ 8 < 10); conversely, the four diamond vertices are exact midpoints of KSvet
NS and (0, 1, 0, −1) = 1 (1, 1, 1 , −1) +
since (1, 0, −1, 0) = 12 (1, 13 , −1, 1) + 12 (1, − 31 , −1, −1) ∈ KSvet
2
3
1
1
NS
NS
2 (−1, 1, − 3 , −1) ∈ KSvet , so KSvet ∩ ΠSvet = {|x0 | + |x1 | ≤ 1}. (3) For KL , the four Mermin
facets give |4x0 | ≤ 2 and |4x1 | ≤ 2, i.e. [− 21 , 21 ]2 , on which every WWZB facet holds automatically;
10


conversely ( 12 , 12 , − 12 , − 21 ) = 34 (1, 31 , − 13 , −1) + 41 (−1, 1, −1, 1) ∈ KL and its sign orbits span [− 12 , 21 ]2 .
(4) For KQ = T3 , fix any ϕ ∈ [0, 2π) and consider w(ϕ) = (cos ϕ, 3 sin ϕ, −3 cos ϕ, − sin ϕ). Direct
computation gives c0 = 10, c1 = − 32 sin(2ϕ), c2 = −3, and c3 = − 12 sin(2ϕ), so the linear t-terms
cancel identically:
|Pw(ϕ) (eiθ )|2 = 16 − 4t2 3 + sin(2ϕ) t ≤ 16


∀t ∈ [−1, 1].

Hence hKQ (w(ϕ)) = 4, giving 4(x0 cos ϕ+x1 sin ϕ) = w(ϕ)·x ≤ 4 for every ϕ ∈ [0, 2π), i.e. x20 +x21 ≤ 1.
Conversely, setting θ = π2 in (4) traces the entire unit circle (cos γ, − sin γ, − cos γ, sin γ) ∈ KQ ∩
ΠSvet .

4

NS
Double Volume Dominance of KQ over KSvet

NS : (i) Evaluating (11) at
Proof of Theorem 1.4. First, the two crossing witnesses establish KQ ∥ KSvet
π
21
20
(p, q) = (1, 1) (θ = 2 ) and (r, s) = (5, −2) (cos γ = 29 , sin γ = − 29 ) gives the exact three-qubit GHZ
164
20
21
20
correlation xsvet = ( 21
29 , 29 , − 29 , − 29 ) ∈ KQ with Svetlichny value (1, 3, −3, −1) · xsvet = 29 > 4,
1
NS . (ii) The Popescu-Rohrlich bilocal extreme vertex p
NS
hence xsvet ∈
/ KSvet
PR = (1, 1, 3 , −1) ∈ KSvet
20
achieves W1 · pPR = 1 + 3 + 1 + 3 = 8 > 3 = hKQ (W1 ), hence pPR ∈
/ KQ .
◦ are invariant under the order-8 group G
Order-8 symmetry group. Both KQ = T3 and KQ
8
generated by negation x 7→ −x (γ 7→ γ + π), alternating sign (x0 , x1 , x2 , x3 ) 7→ (x0 , −x1 , x2 , −x3 )
(θ 7→ θ + π), and coordinate reversal (x0 , x1 , x2 , x3 ) 7→ (x3 , x2 , x1 , x0 ) (z 7→ z −1 ). Indeed, for
Pw (z) on |z| = 1, |P−w (z)| = |Pw (z)|, |P(w0 ,−w1 ,w2 ,−w3 ) (−z)| = |Pw (z)|, and |P(w3 ,w2 ,w1 ,w0 ) (z)| =
|z 3 Pw (z −1 )| = |Pw (z −1 )|.
2

2

Primal polytope Pprimal ⊂ KQ . For integer pairs (p, q) and (r, s), set cos θ = pp2 −q
, sin θ = p22pq
,
+q 2
+q 2
2

2

cos γ = rr2 −s
, sin γ = r22rs
. Then xk = Re (cos γ + i sin γ)(cos θ + i sin θ)k ∈ Q (k = 0, . . . , 3)
+s2
+s2
defines a rational point of the generating surface of T3 = KQ . Take the 5 × 3 grid


(p, q) ∈ {(1, 0), (3, 1), (2, 1), (4, 3), (1, 1)},

(r, s) ∈ {(1, 0), (2, 1), (1, 1)},

and close the resulting 15 points under G8 . This gives 93 distinct rational points of KQ , and Pprimal is
their convex hull. Exactly 80 of the 93 points are vertices; the other 13 satisfy all facet inequalities of
the convex hull of the 80. Lemma 2.1 applied to a lexicographic pulling triangulation (412 simplices,
392 facet hyperplanes, generic-ray hit counts (1, 1, 1)) gives
Vol4 (KQ ) ≥ Vol4 (Pprimal ) =

8240940326328
32
NS
≈ 10.80156530 >
= Vol4 (KSvet
).
762939453125
3

The relative margin is about 1.3%. Since the computation is exact over Q, the size of the margin
plays no role in the validity of the inequality. The Qhull recomputation from the 93 points alone
agrees to relative accuracy 10−9 .
◦ . Table 4 lists 22 vectors w (m) ∈ Q4 and integer scales S > 0, and
Dual polytope Pdual ⊂ KQ
m
Table 5 lists integer symmetric matrices Q(m) ∈ Z4×4 . For each m, exact LDL⊤ elimination over Q
shows that every pivot of Q(m) is strictly positive, so Q(m) ≻ 0. Moreover the four diagonal sums of
Q(m) /Sm satisfy (7). By the identity in Step III,
−1
1 − |Pw(m) (eiθ )|2 = Sm
e(eiθ )∗ Q(m) e(eiθ ) > 0

∀θ ∈ R,

◦ ). This direction uses only the elementary identity, not the converse half of the
so w(m) ∈ int(KQ
◦ , the G -orbits of the 22 vectors (160 distinct points,
Fejer-Riesz theorem. By G8 -invariance of KQ
8
◦
all of them vertices) lie in KQ , and Pdual is their convex hull. Lemma 2.1 applied to a triangulation
with 844 simplices (836 facet hyperplanes, generic-ray hit counts (1, 1, 1)) gives

479387086890471999607734336752837965748548450625
412327385406881540111828675565969948864173699208
11
NS ◦
≈ 1.16263703 >
= Vol4 ((KSvet
) ),
10

◦
Vol4 (KQ
) ≥ Vol4 (Pdual ) =

11


Table 2: Complete five-tier exact support atlas across seven benchmark rays in the S3 -symmetric
tripartite (3, 2, 2) space. Every value is exact; decimals are shown for comparison.
hKNS (w)

hKQ (w)

hKNS (w)

Ordering

2
4

hKbiQ (w)
√
2 2 ≈ 2.828
4

4
4

4
4 2 ≈ 5.657

4
8

NS = K = K
KL < KbiQ < KSvet
Q
NS
NS < K < K
KL = KbiQ = KSvet
Q
NS

Degree-10 F10 (1, 3, 9, −3)

10

10

10

16

NS < K < K
KL = KbiQ = KSvet
Q
NS

WWZB W1 (1, 3, 3, −3)
Facet_sym (2, 3, −3, −2)
Tilt_2 T2 (1, 6, −3, −2)
Asym_A (1, 2, −3, 0)

4
6
6
4

10
10
12
6

NS < K
KL < KbiQ < KQ < KSvet
NS
NS < K < K
KL = KbiQ = KSvet
Q
NS
NS < K < K
KL < KbiQ < KSvet
Q
NS
NS < K
KL = KbiQ < KQ < KSvet
NS

Ray w = (w0 , w1 , w2 , w3 )

hKL (w)

Mermin (1, 0, −3, 0)
Svetlichny (1, 3, −3, −1)

√
4 2 ≈ 5.657
6
√
2 10 ≈ 6.325
4

Svet

√

q

16
≈ 10.452
100 + √
3

8
6
8
14
≈
4.667
3

20
3 ≈ 6.667
√

3 6 ≈ 7.348
√
4 5 ≈ 8.944
√8 ≈ 4.619
3

again confirmed by an independent Qhull recomputation from the 160 points. Multiplying the two
NS
bounds gives M0 (KQ ) ≥ Vol4 (Pprimal ) Vol4 (Pdual ) ≈ 12.55829981 > 176
15 = M0 (KSvet ).
Reproducibility. Both polytopes are determined by data printed in this paper: the grid above,
and Tables 4 and 5. Their volumes are intrinsic to these vertex sets and can be recomputed with
any exact convex-hull code. The supplied triangulations (in data/exact_tripartite_certs.json
of the supplementary artifact bundle) serve only as certificates, and they are checked by Lemma
2.1.
◦ ) and M (K ) are not
Remark 4.1 (What is not claimed). The exact values of Vol4 (KQ ), Vol4 (KQ
0
Q
determined here. Theorem 1.4 gives only the certified lower bounds above, which suffice for the
NS .
strict comparisons with KSvet

5

Bi-Quantum Envelope, Opposite Five-Tier Chains, and the N = 4
Gram Identity

Proof of Theorem 1.5. (a) Exact bi-quantum support function. By S3 -symmetry and convexity,
hKbiQ (w) is attained on an extreme correlation factorizing across A|BC, where A is deterministic
(a0 , a1 ∈ {±1}; by overall negation x 7→ −x we fix a0 = +1 and a1 ∈ {±1}) and BC carries an
arbitrary bipartite (2, 2, 2) quantum correlation ejk = ⟨Bj Ck ⟩. Substituting Eijk = ai ejk into w · x
gives
w · x = p e00 + q (e01 + e10 ) + r e11 ,
with p = w0 + a31 w1 , q = 13 w1 + a31 w2 , and r = 13 w2 + a1 w3 . By Tsirelson’s representation theorem
[20], there exist unit vectors u0 , u1 , v0 , v1 in a real Hilbert space with ejk = uj · vk . Maximizing over
v0 , v1 for fixed u0 , u1 with u0 · u1 = cos θ yields
max

∥v0 ∥=∥v1 ∥=1

(pu0 + qu1 ) · v0 + (qu0 + ru1 ) · v1 = ∥pu0 + qu1 ∥ + ∥qu0 + ru1 ∥,


which is exactly (8).
(b) Twin opposite
−3): at a1 = +1, (p, q, r) =
1 = (1, 3, 3, √
√ √ For W√
√ five-tier
√ strict chains.
(2,
2,
−2),
giving
8
+
8t
+
8
−
8t
=
2
2(
1
+
t
+
1
−
t)
≤
4
2 (equality at t =
√
√ 0, since
√
√
2
2
( 1+t+ 1−
√t) = 2 + 2 1 − t ≤ 4); at a1 = −1, (p, q, r) =
√ (0, 0, 4), giving 4 < 4 2. Thus
hKbiQ (W1 ) = 4 2 ≈ 5.656854, establishing the strict chain 4 < 4 2 < 20
< 8 < 10.
√
√3
√
For √
T2 = (1, 6, −3,
a1 = +1,
(p, q, r) = (3, 1, −3), giving 10 + 6t + 10 − 6t ≤ 2 10
√
√ −2): at
2
2
(since ( 10 + 6t +
at t = 0); at a1 = −1, (p, q, r) =
√ − 36t ≤ 40, equality √
√ 10 − 6t)√ = 20 + 2 100
(−1, 3, 1), giving 10 − 6t + 10 + 6t ≤ 2 10. Thus hKbiQ (T2 ) = 2 10 ≈ 6.324555, establishing the
√
√
reversed strict chain 6 < 2 10 < 8 < 4 5 < 12. All seven benchmark rays are collected in Table 2.
(3)

(3)

(c) The N = 4 analogue of the Gram identity. Expand ⟨S1 , S2 ⟩ = 19 Re⟨X ∗ Y ⟩ over the
nine pairs X ∈ {B1 C0 D0 , B0 C1 D0 , B0 C0 D1 }, Y ∈ {B1 C1 D0 , B1 C0 D1 , B0 C1 D1 }. Six pairs agree in
two of the three parties, and Bj2 = Ck2 = Dℓ2 = I reduces them to Re⟨C0 C1 ⟩, Re⟨D0 D1 ⟩ or Re⟨B0 B1 ⟩,
12

P


each occurring twice. Their total is 6a. The three complementary pairs give (B1 B0 )(C0 C1 )(D0 D1 ),
(3)
(3)
(B0 B1 )(C1 C0 )(D0 D1 ) and (B0 B1 )(C0 C1 )(D1 D0 ), with total 3q3 . Hence ⟨S1 , S2 ⟩ = 23 a + 13 q3 ,
which equals a exactly when q3 = a. At N = 3 the corresponding overlap ⟨y0 , y1 ⟩ involves only two
parties, so no complementary term arises and the identity ⟨y0 , y1 ⟩ = a holds for all states.
For the witness, take |000⟩ with B0 = C0 = D0 = Z and B1 = C1 = D1 = 35 Z + 45 X. Then
B0 B1 = 35 I + 45 iY and B1 B0 = 35 I − 45 iY , and likewise for C and D. Since ⟨0|Y |0⟩ = 0, each of the
(3)

(3)

27
59
three degree-6 moments equals ( 35 )3 . So a = 35 , q3 = 125
, and ⟨S1 , S2 ⟩ = 125
, which differs from a
16
by 125 . This shows only that Step I cannot be copied verbatim at N = 4. It does not exhibit any
four-party correlation outside the analogous trigonometric body.

6

Verification and Scope

The computational and formal claims are checked by three tools in the supplementary artifact bundle.
Table 3 states exactly what each one checks.
1. Exact rational verifier. scripts/verify_zero_float.py uses only the Python standard
library (fractions, json, hashlib, ast, itertools). It audits its own syntax tree and
reports AST_AUDIT = (0, 0, 0): no float literals, no float() calls, no numerical libraries. It
performs the following checks:
• it reconstructs the 64 deterministic strategies and the 20 bilocal points;
• it checks the facet completeness of KL and the identification with the 16 symmetric
WWZB inequalities;
• it checks the 8-dimensional facet lifts of the degree-10 and Svetlichny inequalities;
• it evaluates the three-qubit Born rule over the Gaussian rationals Q[i] for the four GHZ
witnesses;
NS , (KNS )◦ , P
• it verifies all six volumes (KL , KL◦ , KSvet
primal , Pdual ) via conditions (i) to
Svet
(iv) of Lemma 2.1;

• it checks that Pprimal is the convex hull of the 93 grid points and that Pdual is generated
by the 22 printed vectors;
• it performs the 22 exact LDL⊤ Fejer-Riesz checks and the arithmetic of the N = 4
witness;
• it runs five red controls, including the degree-2 cover of Section 2.
It writes eight SHA-256-hashed certificates C01 to C08 and a manifest.
2. Test suite. tests/test_suite.py has 31 tests and passes under pytest -W error. Tests 1
to 28 re-check the certificates and red controls. Tests 29 to 31 use floating point (NumPy/SciPy)
and are independent of the exact pipeline:
• test 29 recomputes all six volumes with Qhull from the vertex sets alone (for Pprimal , from
the 93 grid points);
• test 30 scans max|z|=1 |Pw (z)| on 200001 angles for the seven rays of Table 2 and the 22
dual generators;
• test 31 is a numerical sanity check of the 5 × 5 matrix (9) on random GHZ points.
These floating-point tests are corroboration, not proof.
3. Lean 4.36.0 (pure Init). lean/TripartiteMomentBodyDuals.lean builds under lake
build --wfail and passes the leanchecker replay. Its 21 theorems check finite integer
statements only:
• validity of the listed inequalities on all deterministic and bilocal boxes;
13


Table 3: Scope of each verification layer.
Result / component

Lean 4.36.0 (finite integer
facts only)

Exact-Q Python verifier

KL : 8 vertices, 16 facets
= symmetric WWZB

9
Validity on all 64
Volumes 128
27 , 4 by
strategies; facet-list
Lemma 2.1; WWZB
completeness by sign
identification (C01)
patterns; v1 typos invalid
(thm_01, thm_21)
NS : 64 A|BC product Validity of all 20
Facets and volumes 32
KSvet
3 ,
11
boxes, 20 distinct
inequalities on the 64
by
Lemma
2.1;
8-dim
10
images, 12 extreme
boxes (thm_02); not
lifts (C02)
facetness
points, 20 facets
Q[i] Born rule for 4 GHZ
Collapse
Matrix identity (10)
witnesses (C03)
KNPAAB = KQ = T3 and (thm_03); trigonometric
polar description
and Gram identities
(thm_04, thm_05,
thm_20)
Brackets and support
Seven-ray quantum and Factored polynomial
values (C06)
bi-quantum values
identities (thm_06 to
thm_13), rational
brackets (thm_18)
Volume dominance
Crossing witnesses
Lemma 2.1 incl.
Vol4 (Pprimal ) > 32
,
degree-one ray test; 22
(thm_16);
comparison
of
3
Vol4 (Pdual ) > 11
LDL⊤ certificates (C04,
the
supplied
volume
10
C05)
numbers (thm_17)
16
N = 4 Gram identity
Arithmetic of the witness Witness and gap 125
fails for one state
(thm_19)
(C07)

Manuscript proof /
open status
Theorem 1.1(a)

Theorem 1.1(b);
facetness in full
probability space not
addressed
Unitary extension,
separation, Fejer-Riesz
(Theorem 1.2)
Optimization and
Tsirelson envelope
(Theorems 1.2, 1.5)
Exact Vol4 (KQ ),
◦ ), M (K )
Vol4 (KQ
0
Q
open
(4,2,2)

Whether KQ
collapses to the
analogous
trigonometric body is
open

• completeness of the KL facet list, via the 16 distinct sign patterns, and invalidity of the
two erroneous v1 inequalities;
• the Gram equality (10) as a matrix identity;
• the polynomial identities behind (7) and the seven ray ceilings;
• the Born-rule witnesses;
11
176
• comparisons of the supplied rational volume numbers with 32
3 , 10 and 15 .
NS ,
Lean does not verify the following: any volume or triangulation, the facet property for KSvet
the spectral (unitary-extension) step, the separation argument, or the Fejer-Riesz theorem.
These rest on the manuscript proofs and, for volumes, on the Python verifier. #print axioms
reports 8 theorems with no axioms, 2 depending only on propext, and 11 depending on
propext and Quot.sound. No theorem uses sorry, Classical.choice or native_decide.

14


A

Finite Witness Atlas

A.1

NS
Vertices and Facets of KL and KSvet

The 8 vertices of KL are ±(1, 1, 1, 1), ±(1, 13 , − 31 , −1), ±(1, − 13 , − 31 , 1), and ±(1, −1, 1, −1). Its 16
facets are:
±x0 ≤ 1,

±x3 ≤ 1,

±(x0 − 3x2 ) ≤ 2,

±(3x1 − x3 ) ≤ 2,

±(x0 + 3x1 + 3x2 − 3x3 ) ≤ 4,

±(x0 − 3x1 + 3x2 + 3x3 ) ≤ 4,

±(3x0 + 3x1 − 3x2 + x3 ) ≤ 4,

±(3x0 − 3x1 − 3x2 − x3 ) ≤ 4.

This list is identical to the one checked by the verifier (C01) and by thm_01 and thm_21 in Lean.
NS are ±(1, 1, 1, 1), ±(1, −1, 1, −1), ±(1, 1, 1 , −1), ±(1, −1, 1 , 1),
The 12 extreme vertices of KSvet
3
3
1
1
±(1, 3 , −1, 1), and ±(1, − 3 , −1, −1). Its 20 facets are the 8 hypercube bounds ±xk ≤ 1, the 4
Svetlichny bounds ±(x0 + 3x1 − 3x2 − x3 ) ≤ 4 and ±(x0 − 3x1 − 3x2 + x3 ) ≤ 4, and the 8 degree-10
facets (3).

A.2

Pure-Rational Three-Qubit GHZ Born-Rule Witnesses
2

2

2

2

Each witness below is realized by (11) with cos θ = pp2 −q
, sin θ = p22pq
, cos γ = rr2 −s
, sin γ = r22rs
:
+q 2
+q 2
+s2
+s2
• Mermin (1, 0, −3, 0): (p, q) = (1, 1), (r, s) = (1, 0) =⇒ x = (1, 0, −1, 0), value 4.
20
21
20
• Svetlichny (1, 3, −3, −1): (p, q) = (1, 1), (r, s) = (5, −2) =⇒ x = ( 21
29 , 29 , − 29 , − 29 ), value
164
29 ≈ 5.655172 > 4.
176 756 136
• Degree-10 F10 (1, 3, 9, −3): (p, q) = (2, 1), (r, s) = (7, −5) =⇒ x = ( 12
37 , 185 , 925 , 4625 ), value
48312
4625 ≈ 10.445838 > 10.
80
39
80
• Tilt_2 (1, 6, −3, −2): (p, q) = (1, 1), (r, s) = (8, −5) =⇒ x = ( 39
89 , 89 , − 89 , − 89 ), value
796
89 ≈ 8.943820 > 8.

A.3

The 22 Fejer-Riesz Dual Generators of Pdual

Table 4 lists all 22 G8 -orbit representatives w(m) ∈ Q4 and integer scales Sm , and Table 5 lists all 22
certifying matrices Q(m) , so every dual certificate can be checked by hand or with any exact arithmetic
10 10 10
package. As a worked example, generator #4 along the Svetlichny ray w(4) = (− 10
57 , − 19 , 19 , 57 )
(S4 = 201438) is certified by the pure-integer strictly positive-definite matrix
19360 6200 18600 6200
 6200 19360 6200 18600


Q(4) = 
 ≻ 0,
18600 6200 19360 6200 
6200 18600 6200 19358




whose diagonal sums (77438, 18600, 37200, 6200) divided by 201438 = 62 × 3249 match (1 −
1249 300
600
100
c0 , −c1 , −c2 , −c3 ) = ( 3249
, 3249 , 3249
, 3249
) exactly.

A.4

Artifact SHA-256 Digests

The supplementary artifact bundle contains the files below. The triangulations in the data file are
certificates only; the vertex sets of Pprimal and Pdual are determined by Section 4 and Tables 4 and 5.
• data/exact_tripartite_certs.json:
af5098a2d60c3df1aa977fd2b5ef82578007764187b372603949729e9459ce60

15


◦ ) and integer Fejer-Riesz scales S
Table 4: All 22 canonical G8 -orbit generators w(m) ∈ int(KQ
m
◦
generating the 160-vertex inscribed dual polytope Pdual ⊂ KQ .

m

Canonical dual vector w(m)

1
2
3
4
5
6
7
8
9
10
11

(− 50
51 , 0, 0, 0)
50
, 0, 0)
(0, − 51
50
(− 201 , 0, 50
67 , 0)
10 10 10
(− 10
57 , − 19 , 19 , 57 )
30 30
10
(− 30
67 , − 67 , 67 , − 67 )
5
5
(− 11
, − 15
22 , 22 , 0)
25
25
25
(− 79
, − 50
79 , 79 , − 79 )
75
25
75
, − 225
(− 263
263 , 263 , − 263 )
30 20
30
(− 30
71 , − 71 , 71 , − 71 )
10 20
10
(− 10
19 , − 19 , 57 , − 57 )
(− 92 , − 31 , 32 , 19 )

Scale Sm

m

Canonical dual vector w(m)

200277
200277
202005
201438
202005
200376
205953
207507
201640
201438
200070

12
13
14
15
16
17
18
19
20
21
22

50 100
50
(− 150
269 , − 269 , 269 , − 269 )
75
25
25
75
(− 157
, − 157
, − 157
, 157
)
30 20
30
(− 59 , − 59 , 59 , 0)
50
150
(− 233
, − 100
233 , 233 , 0)
75 25
(− 25
91 , − 91 , 91 , 0)
50
50
50
(− 150
223 , − 223 , 223 , − 223 )
25 25
25
(− 25
63 , − 42 , 63 , − 126 )
25
25
75
, − 25
(− 136
68 , − 136 , 136 )
50 25
(− 25
53 , − 159 , 53 , 0)
25
25
(− 111
, − 25
37 , 0, 111 )
50
50
50
(− 201
, − 50
67 , 201 , − 201 )

Scale Sm
217083
221841
201898
217156
207025
248645
206388
203456
202248
209457
202005

• scripts/verify_zero_float.py:
7fc14025d18bb1da64334c2dd221912eb5bf79f8f4b5c02e4df37e120c64f5bb

• certificates/MANIFEST.json:
c0c319ccb901c712fd0fadb6de8a79355ca908372c391e052ab128f95da9f730

• lean/TripartiteMomentBodyDuals.lean:
746195b990cbda1d93acea16d55e2324e14702a70cf4a1ca683ba2ab2a2e8734

References
[1] J.-D. Bancal, N. Brunner, N. Gisin, and Y.-C. Liang, Detecting genuine multipartite entanglement
with nonlocality, Phys. Rev. Lett. 106, 020405 (2011).
[2] J.-D. Bancal, J. Barrett, N. Gisin, and S. Pironio, Definitions of multipartite nonlocality, Phys.
Rev. A 88, 014102 (2013).
[3] J.-D. Bancal, N. Gisin, and S. Pironio, Looking for symmetric Bell inequalities, J. Phys. A:
Math. Theor. 43, 385303 (2010).
[4] A. Barvinok and I. Novik, A centrally symmetric version of the cyclic polytope, Discrete Comput.
Geom. 39, 76 to 99 (2008).
[5] J. Bourgain and V. D. Milman, New volume ratio properties for convex symmetric bodies in Rn ,
Invent. Math. 88, 319 to 340 (1987).
[6] C. Caratheodory, Uber den Variabilitatsbereich der Fourier’schen Konstanten von positiven
harmonischen Funktionen, Rend. Circ. Mat. Palermo 32, 193 to 217 (1911).
[7] B. Dumitrescu, Positive Trigonometric Polynomials and Signal Processing Applications, Springer,
Dordrecht (2007).
[8] L. Fejer, Uber trigonometrische Polynome, J. Reine Angew. Math. 146, 53 to 82 (1916).
[9] N. S. Jones, N. Linden, and S. Massar, Extent of multiparticle quantum nonlocality, Phys. Rev.
A 71, 042329 (2005).
16


Table 5: All 22 integer Fejer-Riesz matrices Q(m) = (Qij )0≤i,j≤3 (symmetric; upper triangle shown)
◦ ) for the vectors of Table 4. Each Q(m) is positive definite
and scales Sm certifying w(m) ∈ int(KQ
(all LDL⊤ pivots positive), and the diagonal sums of Q(m) /Sm satisfy (7).
m

Sm

Q00

Q11

Q22

Q33

Q01

Q12

Q23

Q02

Q13

Q03

1
2
3
4
5
6
7
8
9
10
11
12
13
14
15
16
17
18
19
20
21
22

200277
200277
202005
201438
202005
200376
205953
207507
201640
201438
200070
217083
221841
201898
217156
207025
248645
206388
203456
202248
209457
202005

1944
1944
19251
19360
22922
11054
21831
7008
36580
22142
19142
33638
51962
18039
16071
8788
41122
20938
27175
23062
24495
14152

1944
1944
19251
19360
15080
16684
8957
2995
2240
7277
19142
18653
2708
19110
22507
8788
8200
9130
22992
23062
21796
11851

1944
1944
19251
19360
15077
16683
8958
2995
2240
7276
19142
18650
2708
19107
22506
8788
8199
9130
22991
23062
21795
11851

1945
1945
19252
19358
22926
11055
21832
7009
36580
22143
19144
33642
51963
18042
16072
8786
41124
20940
27173
23062
24496
14151

0
0
0
6200
1545
−7888
12014
1875
6313
−4098
4940
−1418
−1875
−4389
10169
0
−7234
4100
−17657
0
−6837
11121

0
0
0
6200
10407
−15274
−3404
1875
−627
1994
4940
10334
−1875
−8622
19661
0
1967
8049
−12813
0
−18200
−9743

0
0
0
6200
1548
−7888
12015
1875
6314
−4096
4940
−1416
−1875
−4389
10170
0
−7233
4101
−17655
0
−6838
11122

0
0
18750
18600
13497
10350
−10313
0
−6000
9299
18525
18748
0
17398
14999
7812
12499
4062
−3437
22500
15937
−12500

0
0
18750
18600
13503
10350
−10312
0
−6000
9301
18525
18752
0
17402
15001
7813
12501
4063
−3438
22500
15938
−12500

0
0
0
6200
−13500
0
−20625
−5625
−36000
−18600
4940
−22500
50625
0
0
0
−37500
−16250
20625
0
10625
−12500

[10] K. Mahler, Ein Ubertragungsprinzip fur konvexe Korper, Casopis Pest. Mat. Fys. 68, 93 to 102
(1939).
[11] Ll. Masanes, Asymptotic violation of Bell inequalities and distillability, Phys. Rev. Lett. 97,
050503 (2006).
[12] N. D. Mermin, Extreme quantum entanglement in a superposition of macroscopically distinct
states, Phys. Rev. Lett. 65, 1838 to 1840 (1990).
[13] M. Navascues, S. Pironio, and A. Acin, A convergent hierarchy of semidefinite programs
characterizing the set of quantum correlations, New J. Phys. 10, 073013 (2008).
[14] F. Riesz, Uber ein Problem des Herrn Caratheodory, J. Reine Angew. Math. 146, 83 to 87
(1916).
[15] R. Sanyal, F. Sottile, and B. Sturmfels, Orbitopes, Mathematika 57, 275 to 314 (2011).
[16] V. Scarani and N. Gisin, Spectral decomposition of Bell’s operators for qubits, J. Phys. A: Math.
Gen. 34, 6043 to 6053 (2001).
[17] Z. Smilansky, Convex hulls of generalized moment curves, Israel J. Math. 52, 115 to 128 (1985).
[18] G. Svetlichny, Distinguishing three-body from two-body nonseparability by a Bell-type inequality,
Phys. Rev. D 35, 3066 to 3069 (1987).
[19] O. Toeplitz, Zur Theorie der quadratischen und bilinearen Formen von unendlichvielen Veranderlichen, Math. Ann. 70, 351 to 376 (1911).

17


[20] B. S. Tsirelson, Quantum generalizations of Bell’s inequality, Lett. Math. Phys. 4, 93 to 100
(1980).
[21] R. F. Werner and M. M. Wolf, All-multipartite Bell-correlation inequalities for two dichotomic
observables per site, Phys. Rev. A 64, 032112 (2001).
[22] M. Zukowski and C. Brukner, Bell’s theorem for general N -qubit states, Phys. Rev. Lett. 88,
210401 (2002).

18

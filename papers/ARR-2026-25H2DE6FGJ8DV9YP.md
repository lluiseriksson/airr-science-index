# Formally Verified Non-Asymptotic Queueing Inequalities: Pollaczek--Khinchine Cumulant Towers, Kingman Waiting--Idle Conservation, Erlang-B/C Pooling Bounds, and Open Jackson Entropic Laws in Lean 4

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-25H2DE6FGJ8DV9YP/](https://airr.science/papers/ARR-2026-25H2DE6FGJ8DV9YP/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-25H2DE6FGJ8DV9YP/ARR-2026-25H2DE6FGJ8DV9YP-v2.pdf](https://airr.science/papers/ARR-2026-25H2DE6FGJ8DV9YP/ARR-2026-25H2DE6FGJ8DV9YP-v2.pdf)
- **AIRR Identifier:** `ARR-2026-25H2DE6FGJ8DV9YP` (`v2`) · **Date:** `2026-12-06` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Probability and Stochastic Processes
- **Keywords:** queueing theory, Pollaczek-Khinchine, Kingman bound, Erlang-C pooling, Jackson networks, information divergence
- **AIRR-RATING-1.4 Screening:** 4.76/10 (5★, n=3 models)
- **DataCite DOI:** [10.5281/zenodo.24655163](https://doi.org/10.5281/zenodo.24655163) · **ARK:** [ark:/77985/a1arr202625h2de6fgj8dv9yp.v2](https://n2t.net/ark:/77985/a1arr202625h2de6fgj8dv9yp.v2)

## How to Cite

> Lluis Eriksson (2026). Formally Verified Non-Asymptotic Queueing Inequalities: Pollaczek--Khinchine Cumulant Towers, Kingman Waiting--Idle Conservation, Erlang-B/C Pooling Bounds, and Open Jackson Entropic Laws in Lean 4. AIRR.SCIENCE, ARR-2026-25H2DE6FGJ8DV9YP (v2). https://airr.science/papers/ARR-2026-25H2DE6FGJ8DV9YP/ https://doi.org/10.5281/zenodo.24655163

```bibtex
@article{arr_2026_25h2de6fgj8dv9yp,
  author  = {Lluis Eriksson},
  title   = {{Formally Verified Non-Asymptotic Queueing Inequalities: Pollaczek--Khinchine Cumulant Towers, Kingman Waiting--Idle Conservation, Erlang-B/C Pooling Bounds, and Open Jackson Entropic Laws in Lean 4}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-25H2DE6FGJ8DV9YP (v2)},
  url     = {https://airr.science/papers/ARR-2026-25H2DE6FGJ8DV9YP/},
  doi     = {10.5281/zenodo.24655163},
}
```

## Abstract

Upgrades ARR-2026-25H2DE6FGJ8DV9YP v1 to a standalone, zero-import, universally quantified Lean 4.36.0 mechanization (lean/QueueingBoundsCore.lean, 104/104 audited public theorems, 0 sorry, 0 warnings under -DwarningAsError=true, 0 custom axioms) paired with an exact-Z/Q stdlib-only Python verifier (src/verify_queueing_v2.py, pytest -W error).

## Full Text

AIRR.SCIENCE · ARR-2026-25H2DE6FGJ8DV9YP v2 [Probability and Stochastic Processes] · 2026-12-05


                                                                                                        Formally Verified Non-Asymptotic Queueing
                                                                                                                        Inequalities:
                                                                                                      Pollaczek–Khinchine Cumulant Towers, Kingman
                                                                                                                Waiting–Idle Conservation,
                                                                                                       Erlang-B/C Pooling Bounds, and Open Jackson
                                                                                                                 Entropic Laws in Lean 4
                                                                                                                                              Lluis Eriksson
                                                                                                                                  Independent Researcher, Östersund, Sweden
                                                                                                                                           editor@airr.science

                                                                                                                                            December 5, 2026


                                                                                                                                                  Abstract
                                                                                                           We present a formally verified non-asymptotic synthesis and standalone Lean 4.36.0 mech-
                                                                                                       anization (lean/QueueingBoundsCore.lean, zero external imports, 104/104 audited public
                                                                                                       theorems: 42 queueing-domain theorems and 62 exact-rational RatQ foundation lemmas,
                                                                                                       0 sorry, 0 warnings under -DwarningAsError=true, 0 custom axioms) of four canonical
                                                                                                       pillars of stochastic queueing theory, paired with an AST-clean (0/0/0) stdlib-only exact-
                                                                                                       Z/Q Python verifier (src/verify_queueing_v2.py, 512 exact checks, 7/7 pytest -W error).
                                                                                                       First, for stable M/G/1 queues (ρ = λm1 ∈ (0, 1)), we mechanize the general Takács/Pollaczek–
                                                                                                       Khinchine k-th moment recursion for all k ≥ 1, derive exact closed forms for the first three cu-
                                                                                                       mulants κ1 , κ2 , κ3 , and prove universal M/D/1 inspection-paradox floors CV2 (W ) ≥ 4−ρ
                                                                                                                                                                                               3ρ > 1,
                                                                                                       κ3 (W )                                   1+2ρ
                                                                                                       E[W ]3    ≥   2
                                                                                                                     ρ2   > 2, and CV2 (W+ ) ≥     3    alongside the exact single-ρ characterization
                                                                                                           2
                                                                                                       CV (W+ ) = 1 ⇐⇒ κ(S) = 3/2 (including an explicit non-exponential two-point wit-
                                                                                                       ness). Second, for stable G/G/1 queues with independent i.i.d. service and interarrival pairs
                                                                                                       (Sn , Tn+1 ) and inter-arrival idle time I := max(0, −(W + X)), we prove exact waiting–idle
                                                                                                       orthogonality and conservation 2δ E[W ] + Var(I) = Var(X), Kingman’s mean sandwich,
                                                                                                       and the Lundberg–Kingman exponential tail ceiling with right skip-free exactness. Third,
                                                                                                       for M/M/c queues, we formalize the exact Erlang-B recursion, falling-factorial reciprocal
                                                                                                       tower, Erlang-B/C duality, the boundary identity C(1, ρ) = ρ, the universal c ≥ 2 sand-
                                                                                                                                    cρ2
                                                                                                       wich ρc < C(c, cρ) ≤ cρ+(c−1)(1−ρ)     < ρ (exact at c = 2), and strict queueing-delay pooling
                                                                                                       ρc−1      E[W (M/M/c)]
                                                                                                         c  < E[Wqq (M/M/1)] < 1c (contrasted with total sojourn time). Fourth, for J-station open
                                                                                                       Jackson networks, we establish exact product-form Shannon entropy, Bernoulli-magnified KL
                                                                                                                                                       (ρ −ρ̃ )2
                                                                                                       divergence, the exact Pearson χ2 -divergence (1−ρ̃jj )(ρ̃jj −ρ2 ) with sharp convergence boundary
                                                                                                                                                                 j

                                                                                                       ρ2j < ρ̃j and Pinsker–χ2 chain, and the exact J-station Jensen load-balancing remainder
                                                                                                       identity with Little’s law sojourn bounds.


                                                                                                  1   Introduction, Prior Literature, and Formal-vs-Analytical Scope
                                                                                                  Classical queueing theory rests on four mathematical pillars: the single-server M/G/1 queue
                                                                                                  initiated by Pollaczek [17] and Khinchine [9] and extended to higher-order moment recursions
                                                                                                  by Takács [18]; the general renewal G/G/1 Lindley recursion [13], Loynes stationarity [15],


                                                                                                                                                        1


Kingman’s variance conservation and martingale tail bounds [10, 11], and Marshall’s idle-time
refinements [16]; Erlang’s multi-server loss and delay systems [5] together with heavy-traffic staffing
theory [6, 8]; and Jackson’s product-form open queueing networks [7] linked to sojourn times
by Little’s law [14], analyzed in standard monographs [12, 1] and equipped with f -divergence
inequalities from information theory [3, 2].
    This Version 2 manuscript upgrades ARR-2026-25H2DE6FGJ8DV9YP v1 with a complete, self-
contained mathematical synthesis and a standalone Lean 4.36.0 [4] formalization. Rather than
claiming priority over the foundational queueing laws of Pollaczek–Khinchine, Takács, Kingman,
Erlang, or Jackson, our contribution is threefold:

 1. Zero-import Lean 4.36.0 mechanization of exact rational queueing laws: Inside the stan-
    dalone module lean/QueueingBoundsCore.lean, we build an explicit positive-denominator
    exact rational layer (RatQ, 62 foundation lemmas) and machine-check 42 universally quantified
    queueing theorems (104/104 audited public theorems total; 0 sorry, 0 custom axioms, and
    0 warnings under -DwarningAsError=true) covering the general Takács k-th moment recursion
    and cumulants κ1 , κ2 , κ3 , discrete Cauchy–Schwarz, Lindley–Kingman conservation, the full
    falling-factorial Erlang-B/C tower and c ≥ 2 pooling sandwich, exact geometric χ2 partial
    sums and closed form, and the exact J-station Jackson load-balancing remainder identity.
 2. Sharpened non-asymptotic bounds and exact remainder identities: We close the order-2
    truncation of v1 by proving the exact M/G/1 third-cumulant ratio floor κ3 (W )/E[W ]3 ≥
    2/ρ2 > 2 (attained iff M/D/1), exhibit an explicit non-exponential two-point service law
    with CV2 (W+ ) ≡ 1, isolate the exact positive single-station geometric χ2 representation
    (ρ − ρ̃)2 /((1 − ρ̃)(ρ̃ − ρ2 )), and derive the exact J-station Jackson Jensen excess Jj=1 (ρj −
                                                                                         P

    ρ̄)2 /((1 − ρj )(1 − ρ̄)2 ).
 3. Self-contained exact-Z/Q computational reproducibility: We archive a stdlib-only exact-
    rational verifier (src/verify_queueing_v2.py, AST 0/0/0: zero float literals, zero float()
    calls, zero third-party imports) passing 512 exact checks and 7/7 live pytest -W error tests
    (tests/test_queueing_v2.py) with zero external repository dependencies.

Remark 1.1 (Explicit Formal-vs-Analytical Scope Calibration). To maintain exact 1:1 fidelity
between claims and artifacts, Table 1 separates what is universally machine-checked in Lean 4.36.0
from what is proved analytically on paper. Specifically, all exact rational recursions, alge-
braic cumulant closures, finite-discrete Cauchy–Schwarz and residual-life identities, pointwise
and expectation-level Lindley–Kingman identities, universal c ≥ 1 / c ≥ 2 Erlang-B/C and
queueing-delay pooling inequalities, geometric χ2 partial sums and closed forms, and Jackson
convexity/monotonicity identities are formalized in lean/QueueingBoundsCore.lean. Measure-
theoretic and transcendental steps—namely Fubini integration for general continuous service
laws S > 0, Loynes existence of the stationary G/G/1 law, optional stopping with the strong
law of large numbers for Cramér–Lundberg exponential tails, and logarithmic Shannon entropy
/ KL divergence / Pinsker’s inequality—are proved completely on paper in Sections 2–5 and
cross-checked in Section 6.


2    M/G/1 Pollaczek–Khinchine Cumulant Tower and Floors
Consider a stable FIFO M/G/1 queue with Poisson arrival rate λ > 0 and i.i.d. strictly positive
service times S > 0 having finite moments mr := E[S r ] < ∞ (r ≥ 1) and traffic intensity
ρ := λm1 ∈ (0, 1). Define the two dimensionless service shape invariants

                                         m1 m3                     m21 m4
                               κ(S) :=         ,       λ4 (S) :=          ,                        (1)
                                          m22                       m32


                                                   2


whenever m3 < ∞ and m4 < ∞, respectively. Recall the Pollaczek–Khinchine Laplace–Stieltjes
transform (LST) of the stationary waiting time W [17, 9, 1]:

                                            1−ρ                           1 − E[e−sS ]
            ϕW (s) := E[e−sW ] =                      ,       ϕR (s) :=                      (s > 0),              (2)
                                         1 − ρ ϕR (s)                        sm1

where R is the equilibrium residual service time with density fR (x) = P(S > x)/m1 on (0, ∞).
          ρ
Let α := 1−ρ > 0, rj := E[Rj ] (r0 := 1), and wk := E[W k ] (w0 := 1).

Theorem 2.1 (Takács–Pollaczek–Khinchine Cumulant Tower and Inspection-Paradox Floors). Let
W be the stationary waiting time of a stable M/G/1 queue with S > 0 a.s. and ρ = λm1 ∈ (0, 1).

(a) (Residual-Life Identity and General Takács k-th Moment Recursion [18].) Whenever mk+1 <
                                                                          mj+1
    ∞, the equilibrium residual service moments satisfy rj = E[Rj ] = (j+1)m   1
                                                                                 (1 ≤ j ≤ k),
        d PG             i.i.d.
    W =    i=1 Ri with Ri ∼ R independent of G ∼ Geom0 (1 − ρ), and for every integer k ≥ 1,

                      k                                                                     k
                                 !                                                                   !
                 ρ X     k    mj+1                                                          X k
          wk =                       wk−j ,                   equivalently        wk = ρ               rj wk−j .   (3)
               1 − ρ j=1 j (j + 1)m1                                                       j=0
                                                                                                 j

(b) (Exact Closed-Form Cumulants κ1 , κ2 , κ3 .) Setting κ1 (W ) := w1 , κ2 (W ) := w2 − w12 =
    Var(W ), and κ3 (W ) := w3 − 3w2 w1 + 2w13 = E[(W − E[W ])3 ] (assuming m4 < ∞ for κ3 ),
                              ρ m2                                               ρ m3
      κ1 (W ) = αr1 =                 ,         κ2 (W ) = (αr1 )2 + αr2 = κ1 (W )2 +     ,
                            1 − ρ 2m1                                          1 − ρ 3m1
                                                                          ρ m3         ρ m4   (4)
      κ3 (W ) = 2(αr1 )3 + 3(αr1 )(αr2 ) + αr3 = 2 κ1 (W )3 + 3 κ1 (W )           +         .
                                                                        1 − ρ 3m1 1 − ρ 4m1

(c) (Universal Unconditional Dispersion and Third-Cumulant Floors.) If m3 < ∞, then κ(S) ≥ 1
    and
                                   κ2 (W )       4(1 − ρ)        4−ρ
                      CV2 (W ) :=           =1+           κ(S) ≥       > 1.              (5)
                                   κ1 (W )2         3ρ            3ρ
    If moreover m4 < ∞, then λ4 (S) ≥ 1 and

                      κ3 (W )         4(1 − ρ)        2(1 − ρ)2          2
                              3
                                = 2 +          κ(S) +      2
                                                                λ4 (S) ≥ 2 > 2.                                    (6)
                      κ1 (W )            ρ                ρ             ρ

    Equality holds in (5) (and in (6)) if and only if S is almost surely constant (M/D/1).
(d) (Conditional Positive-Wait Dispersion Floor and Single-ρ Invariance.) Assume m3 < ∞ and
                                                                      m2
    let W+ := (W | W > 0) (where P(W > 0) = ρ). Then E[W+ ] = 2(1−ρ)m     1
                                                                            and

                                                              4(1 − ρ)        1 + 2ρ
                               CV2 (W+ ) = (2ρ − 1) +                  κ(S) ≥        ,                             (7)
                                                                  3              3
    with equality iff S is a.s. constant (M/D/1). Moreover, for any fixed ρ ∈ (0, 1), CV2 (W+ ) = 1
    holds if and only if κ(S) = 3/2 (hence equivalently for all ρ ∈ (0, 1)). While exponential
    service M/M/1 satisfies κ(S) = 3/2, it is not unique: e.g., the two-point discrete law
    P(S = 1) = 8/9, P(S = 4) = 1/9 has exact moments (m1 , m2 , m3 ) = (4/3, 8/3, 8), κ(S) = 3/2,
    and CV2 (W+ ) = 1 for every ρ ∈ (0, 1).
                                                                                  d PG
Proof. Part (a). Expanding (2) as (1 − ρ) ∞    k      k
                                                  P
                                          k=0 ρ ϕR (s) yields W =                    i=1 Ri by LST uniqueness.
By Tonelli’s theorem on fR (x) = P(S > x)/m1 ,
                                     Z ∞                             "Z           #
                          1                                1            S                   mj+1
                        j                   j                                 j
             rj = E[R ] =                  x P(S > x) dx =    E               x dx =               .
                          m1         0                     m1             0              (j + 1)m1

                                                          3


Rewriting (2) as ϕW (s) = (1 − ρ) + ρ ϕR (s)ϕW (s) and differentiating k ≥ 1 times at s = 0+ via
Leibniz’s rule (justified by mk+1 < ∞, which ensures rj < ∞ for 1 ≤ j ≤ k) gives
                      k                                                               k
                                !                                                               !
             k
                      X k                j       k−j                                X k
        (−1) wk = ρ                 (−1) rj (−1)        wk−j       =⇒ wk = ρwk + ρ               rj wk−j ,
                      j=0
                            j                                                         j=1
                                                                                            j

which rearranges immediately to (3). In Lean 4, takacs_pk_moment_recursion, takacs_leibniz_
fixed_point, and discrete_residual_moment_identity mechanize (3) and the finite-discrete
residual-life identity over RatQ.
     Part (b). Evaluating (3) for k = 1, 2, 3 yields w1 = αr1 , w2 = 2α2 r12 + αr2 , and w3 =
6α r13 + 6α2 r1 r2 + αr3 . Substituting into κ2 = w2 − w12 and κ3 = w3 − 3w2 w1 + 2w13 cancels
   3

the 6α3 r13 terms to 2α3 r13 and reduces 6α2 r1 r2 − 3α2 r1 r2 = 3α2 r1 r2 , yielding (4) (formalized
in pk_cumulant1_closed_form, pk_cumulant2_closed_form, pk_cumulant3_closed_form). Note also
                                                                                     αm
that the cumulant generating function KW (t) = − ln(1−α(ϕR (−t)−1)) = ∞                             m
                                                                              P
                                                                                m=1 m (ϕR (−t)−1)
generates the entire higher cumulant tower inductively.
     Part (c). Applying Cauchy–Schwarz to (S 1/2 , S 3/2 ) gives m22 = (E[S 1/2 S 3/2 ])2 ≤ m1 m3 , so
κ(S) ≥ 1 with equality iff S is a.s. constant (formalized for all finite discrete laws in discrete_
cauchy_schwarz_m2_sq_le_m1_m3). When m4 < ∞, Cauchy–Schwarz on (S, S 2 ) also gives m23 ≤
m2 m4 , so m42 ≤ m21 m23 ≤ m21 m2 m4 ; dividing by m2 > 0 gives m32 ≤ m21 m4 , i.e., λ4 (S) ≥ 1,
with equality again iff S is a.s. constant. Dividing κ2 (W ) by κ1 (W )2 = α2 m22 /(4m21 ) and κ3 (W )
by κ1 (W )3 = α3 m32 /(8m31 ) yields the exact equalities in (5) and (6) (mg1_cv2_from_cumulants,
mg1_skew_ratio_from_cumulants), and substituting κ(S) ≥ 1 and λ4 (S) ≥ 1 yields the universal
                            4(1−ρ)         2
floors 4−ρ
        3ρ > 1 and 2 +         ρ   + 2(1−ρ)
                                        ρ2
                                             = ρ22 > 2 (mg1_cv2_unconditional_floor, mg1_third_
cumulant_floor).
     Part (d). Since R > 0 a.s., {W > 0} = {G ≥ 1} a.s., which has probability ρ. Hence
                       m2
E[W+ ] = w1 /ρ = 2(1−ρ)m   1
                             and E[W+2 ] = w2 /ρ, so

                   E[W+2 ]        w2                                       4(1 − ρ)
    CV2 (W+ ) =            − 1 = ρ 2 − 1 = ρ CV2 (W ) + 1 − 1 = (2ρ − 1) +
                                                         
                         2
                                                                                    κ(S).
                   E[W+ ]         w1                                           3

Applying κ(S) ≥ 1 yields CV2 (W+ ) ≥ 1+2ρ  3  with equality iff S is a.s. constant. At any fixed
ρ ∈ (0, 1), 1−ρ > 0 implies (2ρ−1)+ 43 (1−ρ)κ(S) = 1 ⇐⇒ 43 (1−ρ)(κ(S)− 32 ) = 0 ⇐⇒ κ(S) = 32
(mg1_cv2_conditional_floor_and_invariance). Both S ∼ Exp(µ) (mr = r!/µr =⇒ κ = 3/2) and
the two-point law P(S = 1) = 8/9, P(S = 4) = 1/9 (m1 = 43 , m2 = 83 , m3 = 8 =⇒ κ = 32/3       3
                                                                                       64/9 = 2 )
satisfy this condition.


3    G/G/1 Lindley–Kingman Conservation and Lundberg Tails
Consider a single-server FIFO G/G/1 queue defined by Lindley’s recursion [13]:

                 Wn+1 = max(0, Wn + Xn+1 ),                 Xn+1 := Sn − Tn+1         (n ≥ 0),                  (8)

where Sn ≥ 0 is the service time of customer n and Tn+1 ≥ 0 is the interarrival time between
customers n and n + 1. When (Sn , Tn+1 )n≥0 are i.i.d. with strictly negative drift E[X] = −δ < 0,
                                                                                            d            Pn
Loynes’ theorem [15, 1] guarantees a unique stationary waiting-time law W = supn≥0                           i=1 Xi
                                         d
satisfying W ′ := max(0, W + X) = W with X independent of W . Define the inter-arrival idle
time (the idle time incurred between one arrival and the next, distinct from a full stationary
busy-cycle idle period [10, 16]) by

                                                                   W + X = W ′ − I,    W ′ I = 0 a.s.
                                     
        I := max 0, −(W + X) ≥ 0,                so that                                                        (9)


                                                        4


Theorem 3.1 (G/G/1 Waiting–Idle Conservation and Lundberg–Kingman Tails [10, 11]). Let
(Sn , Tn+1 )n≥0 be i.i.d. nonnegative service and interarrival pairs with Sn independent of Tn+1 (or
more generally i.i.d. increments Xn+1 = Sn − Tn+1 independent of Wn ) having strictly negative
drift E[X] = −δ < 0 and finite variance σX   2 := Var(X) < ∞, and let W be the unique stationary

waiting time of (8) with inter-arrival idle time I := max(0, −(W + X)).
(a) (Exact Waiting–Idle Conservation and Mean Sandwich.) Whenever E[W 2 ] < ∞ (for instance
    when E[X+3 ] < ∞ [1]), the inter-arrival idle time satisfies E[I] = δ and

                                                                                 2
                                                                                σX
                                               2
                          2δ E[W ] + Var(I) = σX ,       E[X+ ] ≤ E[W ] ≤          .            (10)
                                                                                2δ
(b) (Lundberg–Kingman Tail Ceiling and Right Skip-Free Exactness.) Suppose P(X > 0) > 0
                                        ∗
    and there exists θ∗ > 0 solving E[eθ X ] = 1. Then for every x ≥ 0,
                                                     ∗                   1
                                  P(W ≥ x) ≤ e−θ x ,          E[W ] ≤       .                   (11)
                                                                         θ∗
                                                                                           ∗
    Moreover, if X ∈ Z and X ≤ 1 a.s. (right skip-free), then P(W ≥ x) = e−θ x holds with exact
    equality for every integer x ≥ 0.
Proof. Part (a). Pointwise, W + X = W ′ − I and W ′ I = 0 imply (W + X)2 = (W ′ )2 + I 2 and
W ′ ≥ max(0, X) = X+ whenever W ≥ 0 (formalized universally over RatQ in lindley_waiting_
idle_conservation). Since E[W 2 ] < ∞ and E[X 2 ] < ∞, all expectations E[W ], E[I], E[I 2 ] are
finite. Taking expectations in W + X = W ′ − I and using E[W ′ ] = E[W ] yields E[I] = −E[X] = δ.
Taking expectations in W 2 + 2W X + X 2 = (W ′ )2 + I 2 , using independence of W and X
(E[W X] = −δE[W ]) and canceling E[W 2 ] = E[(W ′ )2 ], gives
                         2
            −2δ E[W ] + σX + δ 2 = E[I 2 ] = Var(I) + δ 2 =⇒ 2δ E[W ] + Var(I) = σX
                                                                                  2
                                                                                    .
                                                               2 /(2δ) (kingman_conservation_
Nonnegativity Var(I) ≥ 0 yields Kingman’s upper bound E[W ] ≤ σX
                    ′                         ′
and_bound), while W ≥ X+ yields E[W ] = E[W ] ≥ E[X+ ].
                                                                                  d
    Part (b). Let S0 := 0 and Sn := ni=1 Xi for i.i.d. copies Xi of X, so W = M := supn≥0 Sn . By
                                    P

the strong law of large numbers (SLLN), Sn /n → −δ < 0 a.s., hence Sn → −∞ a.s. Consequently,
the supremum M = supn≥0 Sn is attained at a finite index a.s., so for every x > 0 the hitting time
τx := inf{n ≥ 1 : Sn ≥ x} satisfies {M ≥ x} = {τx < ∞} a.s. (while at x = 0, P(M ≥ 0) = 1 = e0 ).
              ∗               ∗
Because E[eθ X ] = 1, Zn := eθ Sn is a nonnegative martingale with Z0 = 1. Applying the optional
stopping theorem [11] at the bounded stopping time τx ∧ N (N ≥ 1) yields
                                            ∗                        ∗
                      1 = E[Zτx ∧N ] = E eθ Sτx 1{τx ≤N } + E eθ SN 1{τx >N } .
                                                                              
                                                                                                (12)
                                                                                       ∗
Since both terms are nonnegative and Sτx ≥ x on {τx ≤ N }, we obtain 1 ≥ eθ x P(τx ≤ N ); letting
                                                          ∗
N → ∞ gives P(W ≥ x) = P(M ≥ x) = P(τx < ∞) ≤ e−θ x . Integrating P(W > x) ≤ P(W ≥
          ∗
x) ≤ e−θ x over [0, ∞) yields E[W ] ≤ 1/θ∗ .
    Finally, if X ∈ Z with X ≤ 1 a.s. and x ∈ Z≥1 , then on {τx < ∞} the step before hitting
satisfies Sτx −1 < x and Sτx = Sτx −1 + Xτx ≥ x, forcing zero overshoot Sτx = x (right_skip_
                                                                     ∗                ∗
free_zero_overshoot). On {τx > N } we have SN ≤ x − 1, so 0 ≤ eθ SN 1{τx >N } ≤ eθ x , while
                                    ∗
SN → −∞ a.s. (by SLLN) implies eθ SN → 0 a.s. Taking N → ∞ in (12) via bounded convergence
              ∗                                   ∗
yields 1 = eθ x P(τx < ∞), proving P(W ≥ x) = e−θ x .


4    Erlang-B/C Duality and Multi-Server Queueing-Delay Pooling
Consider a stable M/M/c multi-server queue with c ≥ 1 identical exponential servers of rate µ > 0,
Poisson arrival rate λ > 0, offered load a := λ/µ < c, and per-server utilization ρ := a/c ∈ (0, 1).
The Erlang-B blocking probability and Erlang-C delay probability [5, 12] are
                           ac /c!                                 (ac /c!)/(1 − ρ)
            B(c, a) := Pc      m
                                    ,       C(c, a) := Pc−1       m           c
                                                                                         .      (13)
                          m=0 a /m!                          m=0 a /m! + (a /c!)/(1 − ρ)


                                                 5


Theorem 4.1 (Erlang-B/C Reciprocal Tower, c ≥ 2 Sandwich, and Queueing-Delay Pooling).
Let c ≥ 1, µ > 0, ρ ∈ (0, 1), and a = cρ. Set Rc (a) := B(c, a)−1 .

(a) (Exact Falling-Factorial Reciprocal Tower, B–C Duality, and c = 1 Boundary.) For every
    c ≥ 0 and a > 0,
                     c
                     X        c!                                     a B(c, a)                      
          Rc (a) =                  k
                                      ,         B(c + 1, a) =                           B(0, a) := 1 ,    (14)
                     k=0
                         (c − k)! a                             (c + 1) + a B(c, a)

    with 0 < B(c, a) < 1 for all c ≥ 1. For every c ≥ 1 and ρ ∈ (0, 1),
                                                                                   c
                           c B(c, cρ)                                 1                   c!
                                                      C(c, cρ)−1 =                                ρ−k ,
                                                                                  X
        C(c, cρ) =                       ,                             + (1 − ρ)               k
                                                                                                          (15)
                      c − cρ 1 − B(c, cρ)                             ρ           k=2
                                                                                      (c − k)! c

    where for c = 1 the empty sum equals 0 and C(1, ρ) = ρ identically.
(b) (Universal Non-Asymptotic Two-Sided Erlang-C Sandwich for c ≥ 2.) For every c ≥ 2 and
    every ρ ∈ (0, 1),
                                                   cρ2
                           ρc < C(c, cρ) ≤                     < ρ,                   (16)
                                           cρ + (c − 1)(1 − ρ)
                                                                             2ρ               2
    with equality in the middle bound if and only if c = 2 (where C(2, 2ρ) = 1+ρ ).
(c) (Strict Queueing-Delay Pooling vs. Total Sojourn Time.) Let Wq denote the stationary
                                                                         (1)
    M/M/c queueing delay (time in queue before service begins) and Wq that of a single
                                                                             (1)      ρ
    M/M/1 server at the same per-server utilization ρ and service rate µ (E[Wq ] = µ(1−ρ) ).
                  C(c,cρ)
    Then E[Wq ] = cµ(1−ρ) , CV2 (Wq ) = C(c,cρ)
                                          2
                                                − 1 > 1, and for every c ≥ 2 and ρ ∈ (0, 1),

                          ρc−1    E[Wq ]   C(c, cρ)            ρ           1
                               <     (1)
                                         =          ≤                     < .                             (17)
                            c    E[Wq ]      cρ       cρ + (c − 1)(1 − ρ)  c

                                                                                      (1)                 (1)
    By contrast, the total sojourn time Wsoj := Wq + S satisfies 1c E[Wsoj ] < E[Wsoj ] < E[Wsoj ]
    for every c ≥ 2 and ρ ∈ (0, 1), because the mean service time 1/µ does not scale down under
    pooling.

Proof. All algebraic and inequality claims in Parts (a)–(c) are universally mechanized over Nat
and RatQ in lean/QueueingBoundsCore.lean (see the eight Erlang-B/C and queueing-delay pooling
theorems listed in Table 1).
   Part (a). Substituting k = c − m in Rc (a) = cm=0 m! ac!c−m gives Rc (a) = ck=0 (c−k)!
                                                                                      c!
                                               P                             P
                                                                                          ak
                                                                                             , which
obeys Rc+1 (a) = 1 + c+1
                       a Rc (a) > 1 for c ≥ 0; taking reciprocals yields (14) and 0 < B(c, a) < 1
for c ≥ 1. Multiplying numerator and denominator of C(c, a) in (13) by (1 − ρ)c!/ac yields

                                                                     c − cρ(1 − B(c, cρ))
                     C(c, cρ)−1 = 1 + (1 − ρ) Rc (cρ) − 1 =
                                                                 
                                                                                          .
                                                                          c B(c, cρ)
                              c
Separating the k = 1 term cρ    = ρ1 from Rc (cρ) − 1 gives 1 + (1 − ρ) ρ1 = ρ1 , proving (15) and
C(1, ρ) = ρ.
                                                                                 c!
   Part (b). Fix c ≥ 2 and ρ ∈ (0, 1). Every falling-factorial weight pc,k := (c−k)!    = k−1
                                                                                         Q
                                                                                     ck   j=0 (1−j/c)
satisfies 0 < pc,k < 1 for 2 ≤ k ≤ c, with pc,2 = c−1
                                                   c . Replacing each pc,k by 1 yields the strict
                          −1
upper bound on C(c, cρ) via telescoping induction:
                                                             c
                                           −1    1
                                                                ρ−k = ρ−c ,
                                                            X
                                C(c, cρ)        < + (1 − ρ)
                                                 ρ          k=2


                                                        6


so C(c, cρ) > ρc . Conversely, retaining only the k = 2 term in (15) yields

                                    1           c − 1 −2 cρ + (c − 1)(1 − ρ)  1
                  C(c, cρ)−1 ≥        + (1 − ρ)      ρ =           2
                                                                             > ,
                                    ρ             c              cρ           ρ

with equality iff c = 2 (no k ≥ 3 terms). Taking reciprocals proves (16). Note that while
ρc < C(c, cρ) holds universally for every finite c ≥ 2 and ρ ∈ (0, 1), in the Halfin–Whitt heavy-
                                          √
traffic scaling c → ∞ with 1 − ρ = β/ c, ρc → 0 whereas C(c, cρ) converges to a positive
limit [6, 8].
    Part (c). Conditional on queueing (probability C := C(c, cρ)), Wq ∼ Exp(cµ(1 − ρ)) [12],
so Wq ∼ (1 − C)δ0 + C Exp(cµ(1 − ρ)), giving E[Wq ] = cµ(1−ρ)  C
                                                                     and CV2 (Wq ) = C2 − 1 > 1.
Dividing (16) by cρ yields (17). For total sojourn time Wsoj = Wq + S, E[Wsoj ] = E[Wq ] + µ1 <
     (1)             (1)
E[Wq ] + µ1 = E[Wsoj ], while by the lower bound C(c, cρ) > ρc from (16),

                                                                                   c−1
                   (1)     C(c, cρ) − ρ             C(c, cρ) − 1      ρc − 1      X
µ c E[Wsoj ] − E[Wsoj ] =                + (c − 1) =              +c >        +c =     (1 − ρj ) > 0,
                               1−ρ                      1−ρ            1−ρ         j=1

                           (1)
confirming E[Wsoj ]/E[Wsoj ] > 1/c strictly for every c ≥ 2 and ρ ∈ (0, 1).


5    Open Jackson Network Entropic Laws and Load-Balancing
     Bounds
Consider an open Jackson network [7] of J ≥ 1 single-server exponential stations with external
Poisson arrival vector γ ∈ RJ≥0 \ {0} (Γ := Jj=1 γj > 0), service-rate vector µ ∈ RJ>0 , and
                                                     P

substochastic routing matrix P ∈ RJ×J          with spectral radius ρspec (P ) < 1. The unique effective
                                        P∞≥0
arrival vector λ := (I−P ) γ = m=0 (P ⊤ )m γ defines station utilizations ρj := λj /µj . Whenever
                           ⊤   −1

ρj ∈ (0, 1) for all j ∈ {1, . . . , J}, Jackson’s theorem [7] gives the unique product-form stationary
distribution
                                                    J
                                                    Y             n
                                                        (1 − ρj )ρj j    n ∈ ZJ≥0 .
                                                                                 
                            π(n1 , . . . , nJ ) =                                                         (18)
                                                    j=1

For p, q ∈ (0, 1), denote the binary entropy and Bernoulli KL divergence by
                                                                                     p              1−p
 h2 (p) := −p ln p − (1 − p) ln(1 − p),           DKL Bern(p) ∥ Bern(q) := p ln         + (1 − p) ln     , (19)
                                                                                      q              1−q
and define the total variation distance between π and π̃ by
                                               1 X                  1
                           TV(π, π̃) :=             |π(n) − π̃(n)| = ∥π − π̃∥1 .                          (20)
                                               2  J
                                                                    2
                                                n∈Z≥0


Theorem 5.1 (Jackson Product-Form Entropy, Exact χ2 Divergence, and Load-Balancing
Remainder). Let π be the stationary law (18) of a stable J-station open Jackson network with
utilizations ρ ∈ (0, 1)J , total external arrival rate Γ = Jj=1 γj > 0, average load ρ̄ := J1 Jj=1 ρj ,
                                                          P                                  P

and bottleneck load ρmax := max1≤j≤J ρj .

(a) (Exact Shannon Entropy and Bernoulli-Magnified KL Divergence.) For any second stable
    J-station Jackson law π̃ with utilizations ρ̃ ∈ (0, 1)J ,
                            J                                      J                              
                            X h2 (ρj )                             X DKL Bern(ρj ) ∥ Bern(ρ̃j )
                 H(π) =                    ,      DKL (π ∥ π̃) =                                      .   (21)
                            j=1
                                  1 − ρj                           j=1
                                                                                1 − ρj


                                                           7


(b) (Exact Pearson χ2 -Divergence, Sharp Phase Boundary ρ2j < ρ̃j , and Divergence Chain.) The
    Pearson χ2 -divergence χ2 (π ∥ π̃) := n∈ZJ π(n)2 /π̃(n) − 1 is finite if and only if ρ2j < ρ̃j for
                                         P
                                                               ≥0
     every j ∈ {1, . . . , J}, in which case
                                          J                    J
                                                                                                                              !
                         2
                                          Yρ̃j (1 − ρj )2      Y         (ρj − ρ̃j )2
                   1 + χ (π ∥ π̃) =                       2  =    1+                        ,                                      (22)
                                    j=1
                                        (1 − ρ̃j )(ρ̃j − ρj ) j=1    (1 − ρ̃j )(ρ̃j − ρ2j )

                                                                                         (ρ −ρ̃ )2
     with each single-station factor satisfying χ2 (πj ∥ π̃j ) = (1−ρ̃j )(ρ̃j −ρ2 ) ≥ 0 (equal to 0 iff ρj = ρ̃j ),
                                                                                             j   j       j
     and the full divergence chain holds:
                         2 TV(π, π̃)2 ≤ DKL (π ∥ π̃) ≤ ln 1 + χ2 (π ∥ π̃) ≤ χ2 (π ∥ π̃).
                                                                                                     
                                                                                                                                   (23)

(c) (Exact J-Station Jensen Remainder Identity and Little’s Law Sojourn Sandwich.) The
    stationary total population Ntot := Jj=1 Nj satisfies the exact load-balancing remainder
                                          P

    identity
                                               J
                                        J ρ̄   X      (ρj − ρ̄)2
                            E[Ntot ] −       =                       ≥ 0,                (24)
                                       1 − ρ̄ j=1 (1 − ρj )(1 − ρ̄)2
     and together with Little’s law [14] E[Tnet ] = E[Ntot ]/Γ,
                                                                                 J
                           J ρ̄    ρmax                                                ρj        Jρmax
                                                                               X
                      max       ,                          ≤ E[Ntot ] =                      ≤          ,
                          1 − ρ̄ 1 − ρmax                                        j=1
                                                                                     1 −  ρj   1 − ρmax
                                                                                                                                   (25)
                                                                           J
                    1      J ρ̄    ρmax                                 1X      ρj       Jρmax
                                                     
                      max       ,                          ≤ E[Tnet ] =              ≤              ,
                    Γ     1 − ρ̄ 1 − ρmax                               Γ j=1 1 − ρj   Γ(1 − ρmax )

     with equality in the Jensen floor (and in the bottleneck ceiling) if and only if all stations are
     balanced (ρ1 = · · · = ρJ = ρ̄).
Proof. Part (a). By product-form independence in (18), H(π) = Jj=1 H(πj ) and DKL (π ∥ π̃) =
                                                                                                     P
PJ                                                              ρj
  j=1 DKL (πj ∥ π̃j ), where πj ∼ Geom0 (1 − ρj ) has E[Nj ] = 1−ρj . For each factor,

                                                                  −(1 − ρj ) ln(1 − ρj ) − ρj ln ρj   h2 (ρj )
         H(πj ) = −Eπj ln(1 − ρj ) + Nj ln ρj =                                                       =          ,
                                                                                 1 − ρj                 1 − ρj
and identically
                                          "                                  #
                                       1 − ρj          ρj
              DKL (πj ∥ π̃j ) = Eπj ln         + Nj ln
                                       1 − ρ̃j         ρ̃j
                                                    1−ρ                  ρ
                                      (1 − ρj ) ln 1−ρ̃jj + ρj ln ρ̃jj               DKL (Bern(ρj ) ∥ Bern(ρ̃j ))
                                 =                                               =                                .
                                                  1 − ρj                                      1 − ρj
Summing over j = 1, . . . , J yields (21).
   Part (b). By Tonelli’s theorem for nonnegative series on ZJ≥0 ,
                                                                        !nj                                              !nj 
                                     J                                               J           ∞
                                   X Y (1 − ρj )2               ρ2j                  Y(1 − ρj )2 X  ρ2j
            1 + χ2 (π ∥ π̃) =                                                 =                                              .
                                       j=1
                                                 1 − ρ̃j        ρ̃j             j=1
                                                                                       1 − ρ̃j n =0 ρ̃j
                                 n∈ZJ
                                    ≥0
                                                                                                             j


Each positive geometric series converges iff ρ2j /ρ̃j < 1 (i.e., ρ2j < ρ̃j ), with exact N -term partial
                                                                                                             ρ̃ (1−ρ )2
sum Q(ρj , ρ̃j ) 1 − (ρ2j /ρ̃j )N converging monotonically to Q(ρj , ρ̃j ) := (1−ρ̃j )(ρ̃ j−ρ2 ) (formalized in
                                  
                                                                                                                 j   j    j
geom_chi2_partial_sum_exact). Subtracting 1 gives the exact algebraic identity

                                 ρ̃j (1 − 2ρj + ρ2j ) − (1 − ρ̃j )(ρ̃j − ρ2j )       (ρj − ρ̃j )2
           Q(ρj , ρ̃j ) − 1 =                                                  =                        ≥ 0,
                                            (1 − ρ̃j )(ρ̃j − ρ2j )               (1 − ρ̃j )(ρ̃j − ρ2j )

                                                                    8


vanishing iff ρj = ρ̃j (geom_chi2_closed_form_and_nonneg), which establishes (22). For the diver-
gence chain (23): the first inequality 2 TV(π, π̃)2 ≤ DKL (π ∥ π̃) is Pinsker’s inequality [3, 2] under
the 12 ∥ · ∥1 convention (20); the second follows from Jensen’s inequality on the concave logarithm
applied to the random variable L(n) := π(n)/π̃(n) under π:

                       DKL (π ∥ π̃) = Eπ [ln L] ≤ ln Eπ [L] = ln 1 + χ2 (π ∥ π̃) ;
                                                                                


and the third follows from the elementary inequality ln(1 + u) ≤ u for all u ≥ 0.
                            u
   Part (c). Let φ(u) := 1−u   on (0, 1). For any u, ū ∈ (0, 1), direct algebraic verification gives the
exact tangent remainder identity (formalized in jackson_tangent_remainder_identity, alongside
the 2-station strict convexity theorem jackson_load_strict_convex_two):

                                             u − ū        (u − ū)2
                           φ(u) − φ(ū) −             =                  ≥ 0.
                                            (1 − ū)2   (1 − u)(1 − ū)2

Setting u = ρj and ū = ρ̄ and summing over j = 1, . . . , J, the linear term Jj=1 (ρj − ρ̄) = 0 cancels
                                                                                P

identically, yielding (24) with equality iff ρj = ρ̄ for all j. Since φ is strictly positive and strictly
increasing on (0, 1) (jackson_load_strict_mono), φ(ρmax ) ≤ Jj=1 φ(ρj ) ≤ Jφ(ρmax ) with upper
                                                                   P

equality iff ρj = ρmax for all j. Combining with (24) yields the first line of (25), and dividing by
Γ > 0 via Little’s law [14] E[Tnet ] = E[Ntot ]/Γ yields the second line.


6    Lean 4 Formalization Audit and Exact-Z/Q Verification
Every rational algebraic, recursive, and inequality theorem in Sections 2–5 is formalized in
standalone, zero-import Lean 4.36.0 (lean/QueueingBoundsCore.lean, compiled under lean -
DwarningAsError=true with 0 sorry, 0 warnings, and 0 custom axioms). All 104 public theo-
rems (42 queueing-domain theorems + 62 RatQ exact-rational foundation lemmas) are audited via
#print axioms in data/lean_axioms_audit.txt, depending solely on standard Lean core axioms
(propext, Classical.choice, Quot.sound). Table 1 records the 1:1 mapping from paper results to
mechanized Lean identifiers.
    Complementing the universal Lean proofs, src/verify_queueing_v2.py executes 512 exact-
rational (fractions.Fraction, stdlib-only, AST 0/0/0) checks with zero floating-point arithmetic,
validated by 7/7 live tests in tests/test_queueing_v2.py (pytest -W error, report archived in
data/verification_report.json). Table 2 summarizes all four modules, and Figure 1 illustrates
Theorems 2.1(d) and 4.1(b) with exact documented parameters.


                                                    9


Table 1: Exact 1:1 mapping between manuscript theorems and standalone Lean 4.36.0 theorems
in lean/QueueingBoundsCore.lean (104/104 public theorems audited, 0 sorry, 0 custom axioms).
 Manuscript Result    Scope Formalized in Lean 4.36.0                   Public Lean Identifiers
                                                                        (QueueingBoundsCore.*)
 Thm. 2.1(a)–(b)      General Takács k-th recursion (k ≥ 1),             takacs_pk_moment_recursion,
                      Leibniz fixed point, discrete residual-life        takacs_leibniz_fixed_point,
                      identity, exact κ1 , κ2 , κ3                       discrete_residual_moment_identity,
                                                                         pk_cumulant1_closed_form,
                                                                         pk_cumulant2_closed_form,
                                                                         pk_cumulant3_closed_form
 Thm. 2.1(c)–(d)      Universal CV2 (W ), κ3 /κ31 , and CV2 (W+ )        mg1_cv2_from_cumulants,
                      floors; single-ρ κ = 3/2 iff; discrete             mg1_skew_ratio_from_cumulants,
                      Cauchy–Schwarz m22 ≤ m1 m3                         mg1_cv2_unconditional_floor,
                                                                         mg1_third_cumulant_floor, mg1_cv2_
                                                                         conditional_floor_and_invariance,
                                                                         discrete_cauchy_schwarz_m2_sq_le_m1_
                                                                         m3
 Thm. 3.1(a)–(b)      Pointwise Lindley                                  lindley_waiting_idle_conservation,
                      split/orthogonality/squared conservation,          kingman_conservation_and_bound,
                      Kingman 2δ E[W ] + Var(I) = Var(X) &               right_skip_free_zero_overshoot
                      bound, skip-free zero overshoot
 Thm. 4.1(a)–(c)      Erlang-B recursion & (0, 1) bounds,                erlangB_recursion_and_bounds,
                      falling-factorial tower, B–C duality,              erlangBRecip_falling_factorial_sum,
                      C(1, ρ) = ρ, c = 2 exactness, c ≥ 2                erlangC_from_erlangB,
                      sandwich, strict Wq pooling < 1/c                  erlangC_one_eq_rho,
                                                                         erlangCRecip_tail_expansion,
                                                                         erlangC_sandwich_ge_two,
                                                                         erlangC_two_exact,
                                                                         mmc_strict_queueing_delay_pooling
 Thm. 5.1(b)–(c)      Geometric χ2 exact N -term partial sum &           geom_chi2_partial_sum_exact,
                      closed form ≥ 0 (iff ρ = ρ̃), 2-station strict     geom_chi2_closed_form_and_nonneg,
                      convexity, J-station tangent remainder,            jackson_load_strict_convex_two,
                      strict monotonicity                                jackson_tangent_remainder_identity,
                                                                         jackson_load_strict_mono


Table 2: Exact-Z/Q computational verification summary (src/verify_queueing_v2.py, AST 0/0/0,
512 exact checks, 7/7 pytest -W error passed in 0.11 s, zero floating-point error).
 Pillar                    Exact Checks      Parameter Grid / Topologies          Concrete Sharpness Witnesses Verified in
                                                                                  Q
 Thm. 2.1 (M/G/1)                82          9 families (M/D/1, M/M/1,            Exact M/D/1 floor attainment; non-exp
                                             M/E2,3,5 /1, 2-pt & 3-pt discrete)   witness P(S=1) = 98 , P(S=4) = 19 =⇒
                                                        1 19
                                             × 8 ρ ∈ [ 10 , 20 ]; k = 1..5        κ = 32 , CV2 (W+ ) = 1                
 Thm. 3.1 (G/G/1)               258          252 pointwise (W, X) pairs + 6       4-pt skip-free chain 61 , 14 , 31 , 14 :
                                             exact right skip-free chains on        ∗
                                                                                  eθ = 2, δ = 31 ,
                                             {−1, 0, 1} and {−2, −1, 0, 1}
                                                                                  2δ E[W ] + Var(I) = Var(X) = 19
                                                                                                               18
                                                                                                                     2
                                                                                                                   2ρ
 Thm. 4.1 (Erlang-B/C)          120          c ∈ {1, . . . , 20} × 6 exact        Exact C(1, ρ) = ρ, C(2, 2ρ) = 1+ρ   ; strict
                                             ρ ∈ [ 15 , 10
                                                        9
                                                           ], µ = 23              Wq ratio < 1/c vs. sojourn ratio > 1/c
                                                                                  for all c ≥ 2
 Thm. 5.1 (Jackson)              52          4 exact networks (J ∈ {2, 3, 4}      Balanced J=3 exact Jensen equality;
                                             via Q-Gaussian elimination) + 48     divergent boundary
                                             χ2 N =12 partial-sum checks          ρ = 34 , ρ̃ = 21 =⇒ ρ2 /ρ̃ = 89 > 1


                                                              10


        2
      CVM/G/1
    (a)   (W+ ) Conditional Dispersion Floor                      Probability
                                                                   (b) Exact Erlang-C(6, 6ρ) Sandwich
      2.0                                                          1.0
                κ=2 (e.g. H2 )
      1.5                                                         0.75

                M/M/1 & 2-pt (κ= 32 )                                                          ρ
      1.0                                           M/D/1 (κ=1)    0.5
                                                                                     Upper
                                                                                          ρ ) = (16)
                                                                                       1,
                M/E3 /1 (κ= 45 )                                                    C(
                                                                                                        C(6, 6ρ)
                                                                  0.25
       1
       3            Forbidden: CV2 (W+ ) < 1+2ρ                                                               ρ6
                                             3
                                                        ρ                                                                ρ
            0        0.25        0.5    0.75      1.0                    0   0.25          0.5         0.75        1.0


Figure 1: (a) Exact M/G/1 conditional positive-wait dispersion CV2 (W+ ) = (2ρ−1)+ 43 (1−ρ)κ(S)
from (7), displaying the universal M/D/1 floor 1+2ρ
                                                  3   (κ = 1), M/E3 /1 (κ = 54 ), the flat κ = 32
invariant shared by M/M/1 and the two-point law P(S = 1) = 89 , P(S = 4) = 19 , and κ = 2. (b)
Exact Erlang-C(6, 6ρ) computed in Q by src/verify_queueing_v2.py, tightly bracketed by the
                                      6ρ2
two-sided sandwich ρ6 < C(6, 6ρ) < 6ρ+5(1−ρ) < ρ from (16).


7    Scope, Limitations, and Heavy-Traffic Boundaries
Four structural boundaries merit explicit emphasis:
 1. Finite moments and light tails: Theorem 2.1 requires mk+1 < ∞ for the k-th waiting moment
    (m3 < ∞ for CV2 , m4 < ∞ for κ3 ), Theorem 3.1(a) requires E[W 2 ] < ∞, and Theorem 3.1(b)
    requires the Cramér–Lundberg root θ∗ > 0. Subexponential or heavy-tailed service laws
    violate these moment conditions and exhibit non-exponential waiting tails [1].
 2. Halfin–Whitt asymptotic decay of ρc : While (16) holds strictly for every finite c ≥ 2 and
    ρ ∈ (0, 1) (with upper equality at c = 2), in the Halfin–Whitt square-root staffing regime
                           √
    c → ∞ with 1 − ρ = β/ c, ρc → 0 whereas C(c, cρ) converges to a strictly positive limit [6].
                 √
    Retaining O( c) terms in (15) yields refined heavy-traffic expansions [8].
 3. Product-form Markovian assumption: Theorem 5.1 relies critically on Jackson’s product-
    form stationary law (18) for exponential service and Poisson external arrivals; generalized
    non-Markovian networks lack exact geometric marginals.
 4. Lean 4 mechanization boundary: As documented in Remark 1.1 and Table 1, our standalone
    Lean 4.36.0 artifact formally proves all exact rational, recursive, and algebraic queueing
    laws without external libraries; continuous measure theory (Tonelli/Fubini, Loynes existence,
    optional stopping, SLLN) and real logarithms (Shannon entropy, KL divergence, Pinsker’s
    inequality) remain analytic paper proofs verified computationally.


References
 [1] Søren Asmussen. Applied Probability and Queues. Springer, New York, 2nd edition, 2003.
 [2] Thomas M. Cover and Joy A. Thomas. Elements of Information Theory. Wiley-Interscience,
     Hoboken, NJ, 2nd edition, 2006.
 [3] Imre Csiszár. Information-type measures of difference of probability distributions and indirect
     observations. Studia Scientiarum Mathematicarum Hungarica, 2:299–318, 1967.
 [4] Leonardo de Moura and Sebastian Ullrich. The Lean 4 theorem prover and programming
     language. In Automated Deduction – CADE 28, volume 12699 of Lecture Notes in Computer
     Science, pages 625–635. Springer, 2021.

                                                            11


 [5] Agner Krarup Erlang. Solution of some problems in the theory of probabilities of significance
     in automatic telephone exchanges. Post Office Electrical Engineers’ Journal, 10:189–197,
     1917.

 [6] Shlomo Halfin and Ward Whitt. Heavy-traffic limits for queues with many exponential servers.
     Operations Research, 29(3):567–588, 1981.

 [7] James R. Jackson. Networks of waiting lines. Operations Research, 5(4):518–521, 1957.

 [8] A. J. E. M. Janssen, Johan S. H. van Leeuwaarden, and Bert Zwart. Refining square-root
     safety staffing by expanding Erlang C. Operations Research, 59(6):1512–1522, 2011.

 [9] Aleksandr Yakovlevich Khinchine. Mathematical theory of a stationary queue. Matematicheskii
     Sbornik, 39(4):73–84, 1932.

[10] John F. C. Kingman. Some inequalities for the queue GI/G/1. Biometrika, 49(3–4):315–324,
     1962.

[11] John F. C. Kingman. A martingale inequality in the theory of queues. Mathematical
     Proceedings of the Cambridge Philosophical Society, 60(2):359–361, 1964.

[12] Leonard Kleinrock. Queueing Systems, Volume I: Theory. Wiley, New York, 1975.

[13] Dennis V. Lindley. The theory of queues with a single server. Mathematical Proceedings of
     the Cambridge Philosophical Society, 48(2):277–289, 1952.

[14] John D. C. Little. A proof for the queuing formula: L = λW . Operations Research,
     9(3):383–387, 1961.

[15] Robert M. Loynes. The stability of a queue with non-independent inter-arrival and service
     times. Mathematical Proceedings of the Cambridge Philosophical Society, 58(3):497–520, 1962.

[16] Kneale T. Marshall. Some inequalities in queueing. Operations Research, 16(3):651–665, 1968.

[17] Felix Pollaczek. Über eine aufgabe der wahrscheinlichkeitstheorie. i. Mathematische Zeitschrift,
     32:64–100, 1930.

[18] Lajos Takács. Introduction to the Theory of Queues. Oxford University Press, New York,
     1962.


                                                 12

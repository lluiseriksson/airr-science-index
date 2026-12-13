# Spectral overlap and quantum limits of random-time information

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-60E3F54XXD8RBRZ3/](https://airr.science/papers/ARR-2026-60E3F54XXD8RBRZ3/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-60E3F54XXD8RBRZ3/ARR-2026-60E3F54XXD8RBRZ3-v1.pdf](https://airr.science/papers/ARR-2026-60E3F54XXD8RBRZ3/ARR-2026-60E3F54XXD8RBRZ3-v1.pdf)
- **AIRR Identifier:** `ARR-2026-60E3F54XXD8RBRZ3` (`v1`) · **Date:** `2026-12-07` · **License:** `CC-BY-4.0`
- **Authors:** Terence
- **Subjects:** Quantum information
- **Keywords:** quantum metrology, random-time information, spectral overlap, multiparameter quantum estimation, Holevo bound, collective measurements, Hellinger affinity, quantum phase references
- **AIRR-RATING-1.4 Screening:** 6.00/10 (6★, n=1 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr202660e3f54xxd8rbrz3.v1](https://n2t.net/ark:/77985/a1arr202660e3f54xxd8rbrz3.v1)

## How to Cite

> Terence (2026). Spectral overlap and quantum limits of random-time information. AIRR.SCIENCE, ARR-2026-60E3F54XXD8RBRZ3 (v1). https://airr.science/papers/ARR-2026-60E3F54XXD8RBRZ3/

```bibtex
@article{arr_2026_60e3f54xxd8rbrz3,
  author  = {Terence},
  title   = {{Spectral overlap and quantum limits of random-time information}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-60E3F54XXD8RBRZ3 (v1)},
  url     = {https://airr.science/papers/ARR-2026-60E3F54XXD8RBRZ3/},
}
```

## Abstract

A randomly translated pure quantum excitation encodes Fourier components of its latent time distribution through energy-gap coherence. For arbitrary semibounded Hamiltonians we determine the optimal normalized local Fisher traces in the long-window experiment: the collective limit is the minimum weighted harmonic overlap of the spectral probability measure and its translate, while the separate limit is the barycentric concave envelope of squared Hellinger affinity. A time-register converse holds uniformly in copy number without an infinite-time density operator. A gap-aware geometric-ray classification identifies exactly when separate readout attains the collective limit; bounded spectra with positive overlap have strict collective advantage, capped by a factor of two. Geometric mixtures with seeds below the target gap characterize tail saturation, and only the absolutely continuous component contributes to the integrated pointwise limiting optimum. For flat bands near cutoff, conventional timing, optimal separate readout and collective readout have retentions d^2, d/2 and d, respectively, with d = 1 - nu/W and an explicit finite-block guarantee. Under a mean spectral-offset constraint, the separate optimum requires infinite spectral support, unlike the finite-support collective optimum; both share a sharp high-offset asymptote. The separate variational envelope is exact, but whether concavification is necessary remains open. Further results treat finite phase references and simultaneous commensurate harmonics. The bounds concern local random-time encoding, not deterministic shifts or total measurement-implementation energy.

## Full Text

Spectral overlap and quantum limits
                              of random-time information
                                                   Terence
                                               Brooks Photonics

                                             December 6, 2026


                                                   Abstract
          A randomly translated pure quantum excitation encodes Fourier components of its latent time
      distribution through energy-gap coherence. For arbitrary semibounded Hamiltonians we determine
      the optimal normalized local Fisher traces in the long-window experiment: the collective limit is the
      minimum weighted harmonic overlap of the spectral probability measure and its translate, while
      the separate limit is the barycentric concave envelope of squared Hellinger affinity. A time-register
      converse holds uniformly in copy number without an infinite-time density operator. A gap-aware
      geometric-ray classification identifies exactly when separate readout attains the collective limit;
      bounded spectra with positive overlap have strict collective advantage, capped by a factor of two.
      Geometric mixtures with seeds below the target gap characterize tail saturation, and only the
      absolutely continuous component contributes to the integrated pointwise limiting optimum. For
      flat bands near cutoff, conventional timing, optimal separate readout and collective readout have
      retentions d2 , d/2 and d, respectively, with d = 1 − ν/W and an explicit finite-block guarantee.
      Under a mean spectral-offset constraint, the separate optimum requires infinite spectral support,
      unlike the finite-support collective optimum; both share a sharp high-offset asymptote. The separate
      variational envelope is exact, but whether concavification is necessary remains open. Further results
      treat finite phase references and simultaneous commensurate harmonics. The bounds concern local
      random-time encoding, not deterministic shifts or total measurement-implementation energy.


1    Introduction
A detector’s response time does not by itself specify the information obtainable about an emission-time
distribution. Consider a source that emits a fixed quantum excitation at an unknown random time,
with a weak sinusoidal perturbation in the probability density of the emission time. Even an ideal
detector need not retain the Fisher information in the latent time. The question addressed here is how
much can be recovered when the source spectrum is known and the measurement is unrestricted, and
how the answer changes when the measurement lacks a phase reference or is constrained to separate
excitations.
   The physical distinction from deterministic phase estimation is crucial: an unknown Fourier coefficient
of a random-time law multiplies an energy-gap coherence, rather than translating a known waveform.
Weighted twirling and symmetry modes are established [1]; mean-number constraints and the Airy
coefficient in canonical phase estimation are also established [2]. Quantum waveform estimation
[14] instead constrains estimation of a time-varying signal encoded by a Hamiltonian. We build
on multiparameter quantum estimation [7, 3, 5, 11, 10], asymptotic attainability [6, 8, 17, 9], and
prior investigations of multiparameter phase and noise estimation and collective versus separable
measurements [4, 12, 13]. Our focus is the operational conversion from physical energy-measure overlap


                                                       1


to information about a mixing distribution, especially for continuous and singular spectral measures
where a trace-class infinite-time dephased state is unavailable. No novelty is claimed for the general
Holevo duality, classical overlap measures, or the Airy constant themselves.
  In incoherent imaging, a randomly displaced point-spread state gives the same translation-mixture
experiment with momentum in place of energy. Quantum semiparametric estimation treats distri-
butional parameters in this setting [20, 21, 22]. Gong et al. [19] derive approximate linear quantum
Fisher information versus quadratic direct-imaging information for a top-hat pupil, and use Fourier-
domain division to improve high-frequency image recovery experimentally. The linear-versus-quadratic
comparison is therefore not itself novel. The distinction here is exact two-quadrature collective and
separate attainability for general spectral measures in a physical long-window experiment, including
the optimized separate-measurement envelope and explicit finite-block protocols for a temporal flat
band. The spatial analogy does not imply that every multidimensional imaging or unknown-object
problem satisfies our hypotheses.
  The main theorem supplies a directly evaluable scalar functional for the unrestricted limiting
optimum. Its finite-window proof gives quantitative bounds, and its equality construction uses finite
spectral compression. Subsequent sections connect the functional to binary decision risk, source
spectral offset, reference coherence and measurement architecture. Proofs of the results developed here
are included in the article, including a direct collective measurement construction for finite compressed
models.


2    Statistical experiment
Let H be self-adjoint on a separable Hilbert space, with a fixed lower energy edge E∗ on the participating
subspace, and let σ be a fixed density operator. Write Ω = (H −E∗ )/ℏ ≥ 0, and let µ(B) = Tr[σPΩ (B)]
be its spectral probability measure. At target angular frequency ν > 0, choose T = 2πM/ν for positive
integer M and encode
                                        1 + ϵc cos νu + ϵs sin νu
                           pϵ (u) =                               ,         0 ≤ u ≤ T,                 (1)
                                                    T
in a neighborhood of ϵ = 0. The physical state is
                                                Z T
                                         ρϵ =         pϵ (u)e−iΩu σeiΩu du.                            (2)
                                                 0

An arbitrary positive-operator-valued measure (POVM) acts jointly on N independent copies ρ⊗N   ϵ .
At the baseline let FN be the classical Fisher matrix of its outcome law. Define RN = Tr FN /N ,
since the input Fisher block is I2 /2 per event. Parameter-independent channels and ancillas can be
absorbed by POVM   R
                        pullback. All statements below are local at the unmodulated baseline. The
quantity Ē+ = ℏ ωµ(dω) is mean spectral offset above this edge. It is invariant under a common
shift of H and E∗ and is not a measure of carrier energy or of total laboratory energy expenditure.
Physical time is denoted u below; t in ht denotes only the interpolation weight.
   For finite positive measures α, β, set λ = α + β, a = dα/dλ, b = dβ/dλ, and define
                                                                         xy
                                 Z
                   Ht (α, β) =       ht (a, b) dλ,    ht (x, y) =                 ,   0 ≤ t ≤ 1.       (3)
                                                                    tx + (1 − t)y

Pairs with a zero entry contribute zero, including at the endpoints. Homogeneity makes the integral
independent of the dominating measure; Ht is symmetric under exchange of the arguments and
t 7→ 1 − t. Let µν (B) = µ(B − ν) and Jt (µ, ν) = Ht (µν , µ).

                                                           2


3     Exact spectral-overlap law
                                                                    opt
Theorem 1 (Direct collective limit). For a fixed pure source, with RN   (T, ν) the supremum over all
joint POVMs,
                                   opt
                           lim    RN   (2πM/ν, ν) = r(µ, ν) := min Jt (µ, ν).                        (4)
                         M,N →∞                                          0≤t≤1

The upper bound holds as lim supM →∞ supN ≥1 for pure or mixed sources. The lower bound is uniform
in integer M as N → ∞ for a pure source. No spectral regularity or finite mean is needed for this
pointwise statement.

  The normalization and order of limits matter: Eq. (4) is not an exact finite-N or finite-T formula.
For a density s on the positive half-line it gives
                                            Z ∞
                                                         s(ω − ν)s(ω)
                            r(µ, ν) = min                                   dω.                      (5)
                                        t       ν   ts(ω − ν) + (1 − t)s(ω)

For a ladder of spectral masses pn at nν, this becomes r = mint Jt (p), where
                                                    X
                                       Jt (p) =           ht (pn , pn+1 ).                           (6)
                                                    n≥0

The endpoints recover the paired populations; t = 1/2 recovers the additive symmetric-logarithmic-
derivative (SLD) trace envelope. In particular r ≤ µ([ν, ∞)). The minimum, not simply the upper
energy tail or the SLD bound, specifies asymptotic retention.

Finite-window     converse. For a normalized time baseline p(u), center the Fourier scores and
set Iin = 1 − | e−iνu p(u)du|2 > 0. In this more general experiment let RN = Tr FN /(N Iin ). Put
               R
          √
κ(dx) = |dp(x)|2 dx using the unitary Fourier transform with positive exponent, and Q = µ ∗ κ. Then
for every N ,
                                                  mint Jt (Q, ν)
                                                                
                                   RN ≤ min 1,                     .                             (7)
                                                       Iin
A second useful bound, valid for every real b, is
                                                                                      !
                                                                       Q((−∞, b))]2
                                            p                       p
                                     [ Q([b + ν, ∞)) +
                         RN ≤ min 1,                                                      .          (8)
                                                    Iin

The proof uses a mathematical time register in a purification, not a physically accessible clock. Its
Fourier-frequency law is exactly Q. Orthogonal register partitions and Cauchy–Schwarz give the
weighted bound; product-state conditional expectations make it uniform in N . For a rectangular
integer-period baseline, κT (x) = (1 − cos T x)/(πT x2 ) is an approximate identity, and partition
refinement yields the long-window converse. This argument never invokes a trace-class infinite-time
twirl.

3.1   Proof of the finite-window converse
Time-register representation. Purify σ into ψ, taking Ω to act trivially on the purifier. Granting
access to the purifier can only increase accessible Fisher information. For a normalized latent baseline
density p(u), introduce the unit vector
                                            q
                                  Ψ(u) =        p(u)e−iΩu ψ ∈ L2 (R; H).                             (9)

                                                          3


−iωu with law µ(dω), by
                                                                              p
Its register marginal τ is a trace-class mixture of the unit vectors p(u)e
                                                                     −1/2
                                                                          R ixu
the spectral theorem. Use the unitary Fourier transform f (x) = (2π)
                                                          b                e f (u)du. The register
                                       √
frequency law is Q = µ ∗R κ, κ(dx) = | p(x)| dx. Let U be multiplication by e−iνu , a frequency shift
                                       d     2

by +ν. Its mean is ϕ = e−iνu p(u)du. A physical joint POVM {My } defines unnormalized positive
                                        1/2
register operators τy by applying I ⊗ My to Ψ⊗N and tracing the physical system. They sum to τ ⊗N .
Set Py = Tr τy and
                                    N
                                "                 #
                                    X                                     X
                       zy = Tr τy         (Ui − ϕI) ,       Tr FN =              |zy |2 /Py .                 (10)
                                    i=1                                y:Py >0

The real and imaginary parts are the two centered Fourier derivatives, with the imaginary part equal
to the negative sine derivative. This follows by integrating the diagonal latent-time variables. The
input Fisher trace per event is Iin = 1 − |ϕ|2 . Classical data processing gives Tr FN ≤ N Iin .

Weighted partition bound. Partition the register frequency line into En,j = b + nν + Cj , n ∈ Z,
where {Cj } partitions [0, ν). Then U En,j corresponds to En+1,j . Write Ψn,j = (PEn,j ⊗ I)Ψ, qn,j =
∥Ψn,j ∥2 , and let ρ be the physical baseline. For any bounded physical operator B with Tr ρB = 0,
the complex derivative pairing z = ⟨Ψ|U ⊗ B ∗ |Ψ⟩ is a sum of links zn,j = ⟨Ψn+1,j |U ⊗ B ∗ |Ψn,j ⟩.
Cauchy–Schwarz gives

                                       |zn,j |2 ≤ qn+1,j ∥B ∗ Ψn,j ∥2 ,                                       (11)
                                              2                    2
                                       |zn,j | ≤ qn,j ∥BΨn+1,j ∥ .                                            (12)

For links with positive endpoints, combine the inequalities after dividing by the corresponding q.
Multiply the first by t and the second by 1 − t. A weighted Cauchy–Schwarz on the sum gives

              |z|2 ≤ Kt (q){t Tr ρBB ∗ + (1 − t) Tr ρB ∗ B},
                                                                              X
                                                                  Kt (q) =             ht (qn,j , qn+1,j ).   (13)
                                                                                 n,j

The bound is initially for 0 < t < 1, then extends by dominated convergence. Empty links have zero
pairing. All sums are convergent since ht (x, y) ≤ x + y and the link quadratic penalties sum to at
most the corresponding full expectation. The complex centering term vanishes by Tr ρB = 0.
   For the product baseline, take a centered operator BN and define its conditional expectations Bi on
site i by averaging all other sites against ρ. In the left and right quadratic seminorms Tr ρ⊗N BN BN  ∗
         ⊗N    ∗
and Tr ρ BN BN , the embedded conditional expectations are orthogonal projections onto their site
algebras. Indeed the defining partial expectation agrees with the full expectation against every operator
on that site, on either side. Centered distinct-site algebras are orthogonal because the state is a
product. Hence the sum of either seminorm squared of the Bi is at most the respective norm squared
of BN . The derivative pairing of site i depends only on Bi . Applying Eq. (13) and Cauchy–Schwarz
over sites yields
                       |zN |2 ≤ N Kt (q){t Tr ρ⊗N BN BN∗
                                                          + (1 − t) Tr ρ⊗N BN
                                                                            ∗
                                                                              BN }.                  (14)
                                                                                                P
For a bounded complex outcome function f with baseline mean zero, let BN = y fy My . The POVM
map is unital completely positive, so both quadratic penalties are at most y |fy |2 Py . Outcome-space
                                                                              P

L2 duality gives Tr FN ≤ N Kt (q). It suffices to take finite partitions of a general outcome space: the
Fisher scores are conditional expectations of bounded latent scores at each finite N , and the Fisher
trace is the supremum of the corresponding partition traces.


                                                        4


Recovering the measure functional. Use residue coordinates x = b + nν + r and a probability
measure η on r ∈ [0, ν) obtained by summing the residue measures of Q. Let fn denote their densities
with respect to η. As nested finite residue partitions generate the Borel sigma algebra, cell averages of
each fn converge in L1 and almost everywhere to fn by martingale convergence. ForR fixed interior t,
ht is Lipschitz on the positive quadrant; thus each cell-integrated term converges to ht (fn , fn+1 )dη.
The omitted n tails are bounded by the sum of the tail probabilities and vanish. Consequently Kt (q)
converges to Jt (Q, ν). This proves

                                     RN ≤ min{1, min Jt (Q, ν)/Iin }.                                 (15)
                                                      t

For fixed measures the endpoint convention is precisely the limit from the interior by dominated
convergence, so using interior t causes no loss. This is an upper bound, not a general finite-window
equality.

Long-window converse. For rectangular integer-period T , ϕ = 0 and κT (x) = (1 − cos T x)/(πT x2 )
is an approximate identity. Hence QT ⇒ µ. Fix a finite residue partition whose translated boundaries
have zero µ mass; this is possible by avoiding a countable set of atoms. Every bin population converges,
and the full countable population vector converges in ℓ1 because total mass is one. At fixed interior t,
Kt is continuous in that norm. The bound is independent of N , so

                                     lim sup sup RN ≤ Kt (µ bins).                                    (16)
                                      M →∞ N, MN

Refining null-boundary partitions and then taking the infimum over interior t yields Theorem 1. There
is no interchange of a dephasing-state limit and a Fisher-information limit.

3.2   Finite-dimensional attainability and spectral compression
Finite marked ladder. The compressed model has diagonal baseline ρ = diag(aj,n ) and complex
tangent A = j,n cj,n |j, n + 1⟩⟨j, n| with real nonnegative coefficients c, zero whenever an endpoint is
             P

absent. Use the raising tangent convention so Dc = (A + A∗ )/2, Ds = (A − A∗ )/(2i). On populated
support the state is faithful. For one gap define

                                    X            c2j,n
                             Jt =                             ,   r = min Jt .                        (17)
                                    j,n
                                        taj,n + (1 − t)aj,n+1           t


The same weighted bound holds directly: the Fisher trace is the supremum over complex outcome func-
tions of 2ℜ y fy Tr(AN My ) − y |fy |2 Py . Replace the last term by t Tr ρ⊗N B ∗ B + (1 − t) Tr ρ⊗N BB ∗ ,
            P                  P

B = fy My , using unital CP Schwarz. The linear term is 2ℜ Tr(AN B ∗ ), not 2ℜ Tr(AN B). For a
      P

raising entry Bv,w with v the upper and w the lower index, the quadratic coefficient is taw + (1 − t)av .
Completing squares gives at most N Jt ; using lowering entries instead requires exchanging the weights.
The product tangent AN = i ρ⊗(i−1) ⊗ A ⊗ ρ⊗(N −i) connects pairs differing at exactly one site.
                              P

Spectator probabilities cancel between numerator and denominator; summation over spectators gives
the factor N . The diagonal contribution vanishes. Terms with zero probability are excluded on the
fixed support. The same argument works for countable support by nonnegative summation or finite
partitions of outcomes.

Holevo witness. For active r > 0, write B = Xc + iXs with Hermitian locally unbiased observables
and choose B of charge +1. The constraints are Tr ρB = 0, Tr A∗ B = 2, Tr AB = 0. For identity weight


                                                      5


the Holevo objective of this pair is max(Tr ρB ∗ B, Tr ρBB ∗ ). This follows by writing Zab = Tr ρXa Xb
and evaluating Tr ℜZ + ∥ℑZ∥1 . For a minimizing t∗ choose
                                   X                2cj,n
                             B=                                       |j, n + 1⟩⟨j, n|.                  (18)
                                    j,n
                                        r[t∗ aj,n + (1 − t∗ )aj,n+1 ]

The constraints hold. The weighted sum of the two quadratic costs is 4/r. Differentiating Jt shows
that the two costs are equal at an interior minimizer. At t∗ = 0 or 1, the sign of the one-sided
derivative selects the larger cost, so their maximum is still 4/r. Thus the Holevo cost is at most 4/r.
The corresponding lower bound follows also by Cauchy–Schwarz on the unbiasedness constraint, or by
the Fisher argument below. This calculation is a special case of established multiparameter estimation
duality [5]; no new general Holevo formula is claimed.

Lemma 1 (Constructive collective attainability). Consider a finite-dimensional affine model obtained
by parameter-independent processing of iid latent variables, with bounded centered axial scores of
variance 1/2. Assume the baseline is faithful on its fixed support and the active tangents are independent.
     √ positive definite real weight G, joint POVMs admit exactly locally unbiased estimators of
For any
h = N ϵ at zero whose weighted covariance trace converges to the Holevo cost CH (G).

Proof. We give a direct construction to avoid relying on an inference from weak convergence to
untruncated estimator moments. Let Xa be a minimizing collection of Hermitian locally unbiased
observables in the finite-dimensional Holevo optimization: Tr ρXa = 0, Tr(∂i ρ)Xa = δai . Existence
follows from faithfulness, which makes the real quadratic objective coercive on this closed affine space.
Write Zab = Tr ρXa Xb . The objective is Tr GℜZ + ∥G1/2 ℑZG1/2 ∥1 . A finite ancillary system in a
fixed state can cancel the mean commutators at exactly the second term of this cost. Indeed, transform
the observables by G1/2 and put the real antisymmetric matrix K = G1/2 ℑZG1/2 in orthogonal two-
dimensional √          √ each block with K12 = k > 0, use an independent qubit in |0⟩ and the ancillary
              blocks. In
observables k σx , − k σy ; use zero on null blocks. Undo the orthogonal and weight transformations,
obtaining centered ancillary observables Ya . Their imaginary covariance is −ℑZ and their weighted
real covariance trace is ∥K∥1 . Thus the one-site observables Wa = Xa ⊗ I + I ⊗ Ya have, in the
product baseline, zero means, real covariance matrix Vab√= Tr(ρ ⊗ ρA )Wa Wb , and Tr GV = CH (G).
Their means in the local one-site model are exactly ha / N . This is the usual Gaussian covariance
cancellation underlying the Holevo bound [7, 6]. Ordered Gaussian instruments and their finite-sample
analysis are also closely related to the recent construction of Ning [23]. We use the instrument to prove
the bounded-score Fisher bridge directly; no novelty is claimed for the general collective measurement
construction.
                                                        (j)
   For each component form BN,a = N −1/2 N
                                                P
                                                  j=1 Wa . For a fixed resolution η > 0, measure these
observables sequentially with the Gaussian instrument

                         Ky (B) = (2πη 2 )−1/4 exp[−(y − B)2 /(4η 2 )],            y ∈ R.

                                   Ky (B)2 dy = I. The Fourier-weighted instrument in the Heisenberg
                               R
The spectral theorem gives
picture is
                   Z                                         Z
                                                       2 2
                       eity Ky (B)OKy (B) dy = e−η t /2          ei(t/2+s)B Oei(t/2−s)B γη (ds),         (19)

where γη is a centered Gaussian of variance 1/(4η 2 ). This follows entrywise in the spectral basis:
                                               ′     2 2       ′ 2    2
the multiplier for eigenvalues b, b′ is eit(b+b )/2−η t /2−(b−b ) /(8η ) . Therefore the joint characteristic
function of the sequential readout is an average of expectations of ordered products of exponentials of
                            2   2
the BN,a , multiplied by e−η ∥t∥ /2 . For each fixed integration vector s, the total coefficient of observable

                                                         6


a in that product is ta . Because sites commute, the expectation factorizes into the N th power of a
one-site ordered product expectation. Taylor expansion of the finite-dimensional one-site exponentials
gives
                                         itT h − 21 tT V t
                                     1+                    + O(N −3/2 )
                                               N
                                            √
for each fixed s, t, h: the means are ha / N , and at baseline every pair expectation is real and
symmetric, so the ordered quadratic terms depend only on the total coefficients. The O(N −1/2 )
shift of the one-site state affects those quadratic terms only at order N −3/2 . The integrands have
modulus at most one. Dominated convergence and the characteristic-function continuity theorem
now give convergence in distribution of the recorded vector to Zh ∼ N (h, V + η 2 I) under every fixed
local alternative. This construction does not require any spectral nondegeneracy or untruncated
moment-convergence theorem.
  Fix η and a radius R > 0 and clip each readout coordinate to [−R, R], denoting the result by TN .
Bounded continuous functions of the readout, including clipped coordinate products, have convergent
expectations. Thus the limiting mean is mR (h) = E clipR (Zh ) and the baseline covariance tends to
the covariance of clipR (Z0 ). For an axial local displacement h = sei , let SN = N −1/2 j fi (uj ) and
                                                                                        P
      Q                √
Ls = j (1 + sfi (uj )/ N ). Orthogonality of products of independent centered scores gives

                                           N
                                                   !
                                           X     N                  2
                     ∥Ls − 1 − sSN ∥22 =           (s2 /(2N ))k ≤ es /2 − 1 − s2 /2.                (20)
                                           k=2
                                                 k

The latent/outcome law is a classical Markov experiment; the derivative of the estimator mean at zero
is E0 [TN,a SN ]. In particular
                                                                 q
                       Esei TN,a − E0 TN,a                           es2 /2 − 1 − s2 /2
                                           − E0 [TN,a SN ] ≤ R                            .
                                s                                          |s|

For fixed R, round each clipped coordinate to a finite grid of mesh at most 1/N in [−R, R]. The
uniform coordinate error is at most 1/N , so the limiting√ means and baseline covariance are unchanged.
Each derivative of the mean changes by at most 1/( 2N ) by Cauchy–Schwarz, since E0 SN          2 = 1/2.

Thus the following locally unbiased correction can be made on the finite partition induced by the
rounded readout, and the finite-partition Fisher definition applies directly. First let N → ∞ at fixed
s ̸= 0 and then s → 0. The derivative matrices DN converge to DR = diag(Pr(|Z0,a | < R)), by
differentiating the clipped Gaussian means. This diagonal is positive for every R > 0. Using the
                                                                              −1
rounded TN and its exact derivative matrix DN , for large N the estimator DN     (TN − E0 TN ) is exactly
                                              −1                  −T
locally unbiased; its limiting covariance is DR  Cov(clipR (Z0 ))DR  . Let R → ∞ using Gaussian square
integrability and then η ↓ 0. The resulting weighted trace tends to Tr GV = CH (G). A diagonal
choice of fixed resolutions and radii on successively longer ranges of N yields the asserted sequence
(the Holevo lower bound gives the converse). This argument uses bounded estimator moments only,
and no exchange of weak convergence with untruncated moments.

   For two components and G = I2 , the locally unbiased estimator gives Tr Fh ≥ 4/ Tr Cov0 by the
classical Cramér–Rao bound and the trace inequality for positive 2 × 2 matrices. Here Fh = FN /N .
The Holevo witness above yields lim inf RN ≥ r, and the weighted converse yields equality. Zero
tangents carry zero information. The same lemma applies to a finite set of distinct active harmonic
blocks.


                                                       7


Compression of a general pure source. By the cyclic spectral theorem, represent the evolving
pure state in L2 (µ) as the wavefunction e−iωu . Use ω = nν + r, n ≥ 0, r ∈ [0, ν), with residue
                                                         is an isometry into ℓ2 (N0 ) ⊗ L2 (η) carrying this
             P
measure η = n µn and densities fn = dµn /dη.p There
wavefunction to the vector of components fn (r)e     −i(nν+r)u . Measure a finite residue partition {Cj },
retain the cell label, trace out the residue inside each cell, and project the ladder onto 0 ≤ n < L,
mapping the complement to a loss flag. These operations are parameter independent. The common
residue phase cancels under the partial trace. For all integer-period windows, the resulting state has
diagonal baseline and adjacent gap tangent with coefficients
                                       Z                             Z     q
                              aj,n =        fn dη,         cj,n =              fn fn+1 dη.             (21)
                                       Cj                             Cj

The lost probability is independent of u. All output states and tangents are identical for every integer
M . Apply the finite model result.
                                                                                                p
  For fixed L, refine nested residue partitions. The normalized cell integrals of fn and fn fn+1
converge almost everywhere by martingale convergence. In any subsequence of minimizing weights,
pass to a further subsequence with tj → t∗ ∈ [0, 1]. Wherever both limiting densities are positive, the
compressed overlap integrand converges to ht∗ (fn , fn+1 ) even for endpoint weights. Elsewhere use
nonnegativity. Fatou’s lemma gives a lower limit at least the minimum of the truncated exact overlap.
The   upper bound     follows by cellwise Cauchy–Schwarz     with the weighted denominator; explicitly
               2
 Rp               R                       R
(     fn fn+1 ) /( [tfn + (1 − t)fn+1 ]) ≤ ht (fn , fn+1 ). Letting L → ∞ removes uniformly bounded
tails. Thus a fixed finite compression can approach the exact overlap to any accuracy, and its collective
attainability holds uniformly in M . Together with Sec. 3.1, this proves the joint limit for a fixed pure
source. A mixed state may have lower retention even at the same µ; purification is used only for its
upper bound.

3.3   Exact separate-measurement limit for a fixed spectrum
The collective overlap does not by itselfRquantify
                                           √       the advantage over an optimized separate measurement.
Define the Hellinger affinity Aν (ξ) =       ab dλ of a probability measure ξ and its translate ξν , using
the same dominating-measure convention as before. Define
                                                                 Z
                                 S(µ, ν) =         R max             Aν (ξ)2 Π(dξ).                    (22)
                                              Π:     ξ Π(dξ)=µ


Here Π is a probability measure on the space of Borel probability measures on the real line with its
weak topology; the constraint is a barycenter identity of measures. This is a concave-envelope problem
over possible posterior spectral laws, not a claim that a specific classical energy observation generates
those laws.

Theorem 2 (Exact separate limit). For a fixed pure source with arbitrary semibounded Hamiltonian,
the optimized single-copy information at rectangular integer-period windows satisfies

                                       lim R1opt (2πM/ν, ν) = S(µ, ν).                                 (23)
                                    M →∞

For each fixed window the supremum of per-copy retention over fully separable POVMs equals the single-
copy supremum for every finite number of independent copies under the definition in Proposition 6;
hence the same long-window limit is uniform in copy number. For mixed sources the right side is a
converse, not a general equality. No finite moment or spectral regularity is required.


                                                           8


Proof. For a finite-outcome physical POVM, the posterior register states Xy of Sec. 3.1 have spectral
probability measures ξy with average QT . For any finite measurable frequency partition {Bi }, split
Tr Xy U using the projections onto Bi . Cauchy–Schwarz for the Hilbert–Schmidt factors, using
U ∗ PBi U = PBi −ν , gives                     q  X
                                  | Tr Xy U | ≤       ξy (Bi )ξy (Bi − ν).
                                                  i

The infimum of the right side over finite partitions is Aν (ξy ): conditional averaging of the two Radon–
                                                                                                      √
Nikodym densities against their sum converges in L1 along nested generating          partitions, and xy
is continuous and bounded on their normalized density simplex. Thus R1 ≤ Aν (ξ)2 ΠT (dξ) where
                                                                                   R
        P
ΠT = y Py δξy has barycenter QT . For arbitrary outcomes take finite partitions, whose Fisher traces
increase to the supremum. Purification gives the same upper bound for mixed states.
   The affinity is upper semicontinuous under weak convergence of ξ. Indeed, at a given limit measure
one may use nested finite interval partitions with boundaries null for both that measure and its
translate; their affinities converge to the exact affinity, while each such finite partition expression is
continuous at the limit. A pointwise infimum argument gives the asserted upper semicontinuity (also
for the square). Since QT ⇒ µ, the possible ΠT are tight: for any ϵ > 0 choose increasing compact
intervals Kj with supT QT (Kjc ) ≤ ϵ2−j /j along the window sequence. Markov’s inequality gives
probability at most ϵ2−j of ξ(Kjc ) > 1/j. The intersection of the closed sets {ξ : ξ(Kjc ) ≤ 1/j} is tight
and hence compact by Prokhorov’s theorem. The same argument gives compactness of the barycenter-µ
ensemble set, which is closed since barycenters can be tested against bounded continuous functions.
Along any convergent subsequence of near-maximizing ensembles, the limiting ensemble has barycenter
µ. Upper semicontinuity and the bounded portmanteau inequality give lim sup R1opt ≤ S(µ, ν) and
show that the maximum in Eq. (22) exists.
   For the reverse bound use the pure-source residue compression in Sec. 3.2, with finitely many cells
Cj and levels 0 ≤ n < L, and one loss flag. Its diagonal baseline masses are aj,n = µn (Cj ) with
                                                      √
tangent coefficients cj,n as above. Put kj,n = cj,n / aj,n aj,n+1 for nonzero pairs and zero otherwise.
Fix any ensemble Π of barycenter µ. For each law ξ in that ensemble, let bj,n = ξn (Cj ) and let bf be
its remaining probability. These are well-defined measurable quantities; because of the barycenter
condition all absent baseline entries   have zero conditional probability    almost surely. Use posterior
pure vectors with components bj,n einθ+iϕj and flag amplitude bf eiϕf , with common uniform θ and
                                 p                                  p

independent uniform mark phases ϕj , ϕf . Their density operators average to the diagonal compressed
baseline. On its populated support, conjugating these posterior density operators by the inverse square
root of the baseline defines
                         p
                              a normalized POVM. The normalized complex score for each outcome has
           P
modulus j,n<L−1 kj,n bj,n bj,n+1 , because adjacent coherences share the same phase. The achieved
retention is the ensemble average of its square, independently of the integer window length. Both
score components are bounded by one. Partitioning their values into successively finer finite squares
approximates them in outcome L2 by conditional expectations, so the same trace is the supremum of
finite-partition Fisher traces.
                                                          P
   To pass to the limit in this construction, write η = n µn and fn = dµn /dη as in Sec. 3.2. Nested
              p partitions give kj,n → 1 almost everywhere
refining residue
                                                     P
                                                               on {fn fn+1 > 0}, by conditional averaging
of fn , fn+1 , fn fn+1 . For a posterior ξ, set ηξ = n ξn , gn = dξn /dηξ . All fixed η-null exceptional
sets are ηξ -null for almost every ξ by the barycenter identity. Also ξn ({fn = 0}) = 0 for almost every
ξ, simultaneously for countably many n. Consequently kj,n → 1 almost          everywhereRwith respect to
                            √                                              p                  √
the pair-overlap measure gn gn+1 dηξ . Cellwise Cauchy–Schwarz gives bj,n bj,n+1 ≥ Cj gn gn+1 dηξ .
For fixed L, dominated convergence in the latter integrals and Fatou’s lemma over Π bound the lower
limit of achievable retention Rby the squared truncated affinity averaged over Π. Letting L → ∞ by
monotone convergence gives Aν (ξ)2 Π(dξ). The ensemble and finite compression can be chosen for
any target accuracy, uniformly for integer windows. Maximizing gives the lower bound. Separable

                                                      9


domination extends the single-copy converse to each finite N ; repeating the single-copy POVM gives
exactly the same normalized retention at every N . This proves the assertion including its uniformity
in copy number.

  For any pure source the conventional wrapped covariant Fourier timing measurement, when a spectral
amplitude density exists, has retention Aν (µ)2 with a transform-limited amplitude. Equation (22) can
be strictly larger: an optimized measurement effectively resolves spectral marks before phase readout.
Theorem 1 supplies the still larger collective optimum. In particular the exact hierarchy is

                                      Aν (µ)2 ≤ S(µ, ν) ≤ r(µ, ν).                                    (24)

The first inequality uses the single-law ensemble. The second follows operationally from the two
limiting theorems (or from concavity of Ht and A2ν ≤ Ht ). The known Fourier transfer function is
therefore only one member of a hierarchy of information transfer functions for this distributional
experiment.

Corollary 1 (Sharp two-quadrature architecture ratio). For every pure-source spectral probability
measure in Theorems 1 and 2,
                              1          1
                                r(µ, ν) ≤ H1/2 (µν , µ) ≤ S(µ, ν) ≤ r(µ, ν).                          (25)
                              2          2
The factor two is sharp, as shown by the flat-band example below.

Proof. For each finite marked-ladder compression, the SLD of the cosine parameter has raising entries
cj,n /(aj,n + aj,n+1 ) and their conjugate lowering entries. Measuring its spectral projections attains the
one-parameter SLD information j,n c2j,n /(aj,n + aj,n+1 ) = J1/2 /2 at the baseline. The two-quadrature
                                    P

trace of that measurement is at least this value; one can also randomly phase-rotate the measurement
and retain the rotation label to distribute the information symmetrically. The compression convergence
of Sec. 3.2, at fixed t = 1/2, gives the middle inequality. The other two follow from minimization
over t and the collective converse. This factor is a consequence of standard one-parameter SLD
attainability and the two-parameter trace objective, not a new general multiparameter incompatibility
inequality.

Corollary 2 (Exact absence-of-advantage classification). Let µ be supported on [0, ∞) and ν > 0.
Then S(µ, ν) = r(µ, ν) if and only if there is a probability measure M on [0, ∞) × [0, 1) such that
                                        Z X
                                   µ=              (1 − c)ck δx+kν M(dx, dc),                         (26)
                                              k≥0
                                          Z
                                  σ0 :=       (1 − c)δx M(dx, dc) ⊥ µν .                              (27)

Thus equality requires a mixture of geometric rays whose seed measure is mutually singular to the
translated source. In particular, every bounded spectrum with nonzero overlap has 0 < S < r.

Proof. For any minimizing weight t∗ and optimal posterior ensemble, use a, b for the densities of ξν , ξ,
D = t∗ a + (1 − t∗ )b, and C = {ab > 0}. Cauchy–Schwarz gives
                                                                Z
                                               2
                                      Aν (ξ) ≤ Ht∗ (ξν , ξ)          D dλ.
                                                                 C

If t∗ < 1, the original posterior has positive mass below the essential lower  R
                                                                                  edge of its translate: a
probability law with finite lower edge l has positive mass in [l, l + ν). Hence C D < 1, so the integrated

                                                         10


inequality is strict whenever
                          R
                                S > 0, by concavity of Ht∗ . Positive equality therefore requires t∗ = 1.
At this endpoint, H1 = C b dλ. A posterior with positive affinity can saturate Cauchy–Schwarz only if
ξν ≪ ξ and b = ca on C for a constant c = Aν (ξ)2 = H1 (ξν , ξ) > 0. This is equivalent to ξ = cξν + σξ
with σξ ⊥ ξν and mass 1 − c. The case c = 1 is impossible for a semibounded probability law invariant
under a positive translation. For zero-affinity posteriors the same decomposition holds with c = 0,
σξ = ξ. Iteration gives ξ = k≥0 ck (σξ )kν . Equality in the integrated
                              P
                                                                R
                                                                          endpoint bound requires equality
of
R
   the individual  affinity inequalities almost everywhere and    H 1 ν ξ)dΠ R= H1 (µν , µ). The average
                                                                     (ξ  ,
  cξν dΠ is absolutely continuous with respect to µν ; the averaged seed σξ dΠ must therefore be
singular to µν , since H1 (µν , µ) counts exactly the absolutely continuous part of µ relative to µν .
Mixing the normalized seed laws σξ /(1 − c) with the posterior weights gives Eq. (26) and Eq. (27).
The required measure kernels are measurable since c = Aν (ξ)2 is Borel and translation is continuous
on probability laws. When r = 0, µ ⊥ µν and the representation with c = 0 is immediate.
   Conversely, the rays in Eq. (26) Rhave squared affinity c and constitute
                                                                        R
                                                                                     an admissible posterior
ensemble. Their mixture gives S ≥ c dM. The identity µ = σ0 +        R
                                                                           c(ξ    )
                                                                               x,c ν M(dx, dc), with ξx,c the
normalized ray, and the singular seed condition give H1 (µν , µ) = c dM. Since S ≤ r ≤ H1 , equality
follows. A positive-c ray is unbounded, so bounded laws can satisfy the representation only at c = 0,
in which case equality entails zero overlap.

Corollary 3 (Separate tail-saturation classification). Let Tν = µ([ν, ∞)) and let µn be the residue-index
measures on [0, ν). Then S = r = Tν if and only if Eq. (26) admits seeds x ∈ [0, ν), equivalently
                                        Z
                             µn (B) =                 (1 − c)cn M(dr, dc),       n ≥ 0.                 (28)
                                          B×[0,1)
                                                  R
Proof. For an equality representation, Tν = c dM + σ0 ([ν, ∞)) since the translated part lies in [ν, ∞).
Hence equality with the tail holds precisely when the seed measure is confined to [0, ν). The converse
is immediate: these seeds are singular to µν . This is a fixed-gap classification, not a claim of a common
measurement at arbitrary frequencies.

  A shifted geometric ladder illustrates why equality with r is more general than equality with Tν :
µ = k≥0 (1 − c)ck δ(k+2)ν has S = r = c but Tν = 1 for 0 < c < 1. Its seed at 2ν is singular to its
     P

translate. Conversely, mixing a ray with extra seeds on already occupied translated levels need not
preserve equality; the singular-seed condition prevents this ambiguity.


4    Spectral type and physical meaning
Because ht (a, b) ≥ min(a, b), the pure-source limiting optimum is zero precisely when µ ⊥ µν . This
criterion is measure-theoretic, not a statement about the topological support of the spectrum. Write
the Lebesgue decomposition µ = µac + µs . For almost every positive
                                                                 R
                                                                       ν, µs and its translate are mutually
singular: if S is a null support for µs , Tonelli’s theorem gives µs (S − ν)dν = 0. Cross terms between
absolutely continuous and singular measures likewise vanish. Consequently,

                                r(µ, ν) = min Jt (µac , ν)         for a.e. ν > 0.                      (29)
                                              t

When the first moment exists,        Z ∞                    Z ∞
                                            r(µ, ν)dν ≤            ω µac (dω).                          (30)
                                      0                        0
Indeed r ≤ µac ([ν, ∞)) almost everywhere, and Tonelli integrates the tail to its first moment. Thus
singular spectral energy cannot contribute to the Lebesgue-integrated pointwise optimized long-window


                                                          11


information spectrum. Exceptional resonances can carry information; for example the standard Cantor
probability measure has overlap 1/2 at translation 2/3. Eq. (30) is not a claim of one common
measurement over an uncountable band.

                                             A: aligned bands                               B: misaligned bands
   Scaled spectral density


                             3   r = 1/2                                            r=0


                             2


                             1


                             0
                              0.0          0.5     1.0         1.5       2.0 0.0            0.5      1.0    1.5   2.0
                                                   ω/ν                                               ω/ν


Figure 1: Two absolutely continuous spectra with identical mean Ē+ = ℏν and survival probability
1/2 at ν, but distinct collective optima. Both have density 2.5 in units of ω/ν on the indicated bands.
The dashed outline shows the translated low band. Source A overlaps exactly, whereas B has zero
overlap.


Classical decision-theoretic identity. Let a hidden binary variable Z choose µν with probability
t and µ with probability 1 − t, and observe the sampled spectral value X. Bayes’ rule gives Pr(Z = 1 |
X) = ta/[ta + (1 − t)b]. For 0 < t < 1,
                                                              E Var(Z | X)
                                                                           = Ht (µν , µ).                           (31)
                                                                 Var(Z)
For probability measures, the equivalent identity is
                                                                                    (a − b)2
                                                                             Z
                                                         Ht = 1 − t(1 − t)                     dλ.                  (32)
                                                                                 ta + (1 − t)b
These are classical Bayes-risk and divergence identities [16]; the content of Theorem 1 is their exact
connection to a quantum-accessible random-time Fisher trace. The smallest normalized residual
uncertainty over binary priors equals the recoverable collective information. In particular a singular
spectral law can have dense support and still have no information at almost every modulation frequency.

Exact broadband saturation and time-tagging benchmark. If the density s(ω) is nonincreasing
on [0, ∞), then s(ω −R ν) ≥ s(ω) on [ν, ∞). Each overlap term decreases in t, and t = 1 attains the
upper tail: r(µ, ν) = ν∞ s(ω)dω. Hence Eq. (30) is sharp for every such density of finite first moment.
This is a sufficient condition for saturation of the collective area bound; it does not imply that ordinary
time tagging attains the optimum for every nonincreasing spectrum.
  For example, take the normalized spectral amplitude ψ(ω) = Λ−1/2 e−ω/(2Λ) on the half-line, with
Λ > 0. The covariant Fourier time POVM has conditional timing-error density
                                                                        1      1
                                                              K(v) =                  .
                                                                       2πΛ v + (2Λ)−2
                                                                            2


Its characteristic function is e−|ν|/(2Λ) . At the integer-period uniform baseline, retaining the measured
time modulo T makes the wrapped noise convolution exact, giving two-quadrature retention e−ν/Λ .

                                                                          12


Thus this concrete pure wavepacket already attains the collective long-window optimum by separate
time measurements at every integer-period window; the finite-window collective optimum can be larger.
The integral of this single common record’s discrete spectrum tends to Λ under a dense harmonic
grid. For ν = Λ, retention is e−1 ≃ 0.367879. This example uses an exponential spectral density and a
Lorentzian timing-error law, not an exponentially decaying temporal wavepacket. For mixed source
states diagonal in energy, the physical state is time independent and all information is zero despite an
identical spectral probability measure in the pure comparator.

Exact near-cutoff separation. If the spectral law is supported on [0, W ] with ν < W < 2ν,
each residue ladder has at most two occupied positions. Then Theorem 2 yields the explicit formula
S(µ, ν) = H1/2 (µν , µ)/2. To prove this, apply Cauchy–Schwarz to any posterior ξ supported on that
interval: Aν (ξ)2 ≤ ab/(a + b) dλ because the two populations paired at each overlapping energy
                     R

account for disjoint subsets of the original spectral law, and their total is at most one. The functional
on the right is concave in ξ (joint concavity of the harmonic mean, or its infimum representation
by finite partition sums), so averaging over any ensemble cannot exceed H1/2 (µν , µ)/2. Conversely
disintegrate µ by its residue modulo ν. The conditional spectral law is a singleton or doublet; its
squared affinity for a doublet with normalized weights (p, 1 − p) is p(1 − p). Averaging these laws
gives µ and the claimed harmonic-mean value. The residue conditional laws are measurable by the
Radon–Nikodym construction in Sec. 3.2.
   For a pure flat spectral amplitude W −1/2 on [0, W ], set d = 1 − ν/W . The overlap theorem gives
r = d, ordinary covariant time tagging modulo the encoding period has retention d2 because its error
characteristic function is the amplitude autocorrelation d, and the exact optimized separate limit
is d/2. For equality, spectral residue compression modulo ν produces balanced doublets with total
probability q = 2d, and singleton flags otherwise; this is exact at every integer-period window. A
phase-equatorial doublet measurement gives retention 1/4 conditional on success, hence q/4 = d/2.
Neither source spectrum nor photon count is changed by this protocol: unsuccessful flags are included
in the normalization. For N copies the success count K ∼ Binomial(N, q) is parameter independent.
Conditioned on K, measure only the balanced doublets. If Bk denotes the per-copy retention of a
chosen k-doublet measurement, B0 = 0, the total per-emission retention is
                                              N
                                                     !
                                  pair     1 X   N k
                                 RN    =           q (1 − q)N −k kBk .                                 (33)
                                           N k=0 k

For example the spin–Fourier values B1 = 1/4, B2 = 1/3 follow from the construction in Sec. 9;
hence R2pair = d/2 + d2 /3. For a quantitative large-block guarantee, resolve total spin j of k balanced
doublets and use the spin-coherent POVM on each spin-j irrep. The baseline is maximally mixed,
and the uniform spin direction gives mean squared transverse spin 2j 2 /3. The product baseline√     has
E[j(j + 1)] = 3k/4, so the distinct spin-coherent retention Ck = 1/2 − 2E[j]/(3k) ≥ 1/2 − 1/√ 3k, with
C0 = 0. Substituting Ck for Bk in the binomial average and using Jensen’s inequality for K gives
                                                      q
                                          pair
                                         RN    ≥d−       2d/(3N ).                                     (34)

In particular N ≥ 2/(3dϵ2 ) suffices for retention at least (1−ϵ)d in this idealized protocol. At ν = 0.9W ,
ordinary time tagging retains 0.01, optimal separate readout tends to 0.05, and the collective optimum
tends to 0.10; N = 667 is a sufficient (not necessary) block size for 90% of the latter. These are
per-emission Fisher traces, not hardware efficiency estimates. The relative advantage over tagging
diverges at the cutoff but the absolute information vanishes. The collective advantage over the best
separable strategy is a factor of two throughout this near-cutoff interval, not the diverging ratio to
conventional detection.

                                                    13


5    Quantitative finite-window leakage
Split U = G + B with G = U P[b,∞) , B = U P(−∞,b) . Then GG∗ = P[b+ν,∞) , B ∗ B = P(−∞,b) . Center
each by its τ expectation. In the posterior register representation of Sec. 3.1, the sums GN and BN of
centered operators on individual sites satisfy
                          X
                               | Tr τy GN |2 /Py ≤ N [Q([b + ν, ∞)) − | Tr τ G|2 ],                (35)
                           y
                          X
                               | Tr τy BN |2 /Py ≤ N [Q((−∞, b)) − | Tr τ B|2 ].                   (36)
                           y

These are Hilbert–Schmidt Cauchy–Schwarz followed by summation; cross terms vanish by centering
and independence. Minkowski for outcome L2 , dropping the squared means, gives the cutoff inequality
stated above. For a rectangular window, each one-sided tail of κT past δ > 0 is at most 2/(πT δ).
Taking b = −δ gives
                                     q                         √ 2
                    RN ≤ min{1, ( µ([ν − 2δ, ∞)) + η +          η) },     η = 2/(πT δ).            (37)

For µ supported on [0, W ], W < ν, use b = −(ν − W )/2 directly: both tails are at most 4/[πT (ν − W )],
giving RN ≤ min(1, 16/[πT (ν − W )]). For a Gaussian time density with variance τ 2 , κ is Gaussian
                                   2 2
with variance 1/(4τ 2 ) and ϕ = e−ν τ /2 , so both tails are at most Φ[−τ (ν − W )]. The centered-score
normalization follows from Var(cos νu) + Var(sin νu) = 1 − |ϕ|2 , giving RN ≤ min(1, 4Φ[−τ (ν −
             2 2
W )]/(1 − e−ν τ )), with Φ the standard normal CDF.

Sharp rectangular exponent. In L2 ([0, W ], dω) use a flat normalized spectral amplitude and
the canonical Fourier time POVM (isometric Fourier transform followed by time measurement). Its
conditional error density isR K(u) = W sinc2 (W u/2)/(2π), with sinc(x) = sin x/x. Choose a > 0 with
                              a
aW < π, and let g(u) = −a       K(y − u)dy be the probability of the binary time-bin event. Denote
         RT                    RT
I0 (T ) = 0 g(u)du, Ic (T ) = 0 g(u) cos νu du and similarly Is . At integer-period windows the binary
Fisher trace is
                                                  Ic (T )2 + Is (T )2
                                     Rbin (T ) =                      .                           (38)
                                                 I0 (T )[T − I0 (T )]
The even integrable g satisfies I0 (∞) = a. Its nonunitary Fourier transform is G(ω) = 2 sin(aω)(1 −
|ω|/W )+ /ω, continuous at zero and nonnegative, supported on [−W, W ]. Thus Ic (∞) = 0 for ν > W .
Fourier inversion with Abel damping e−ϵu , followed by dominated convergence (the denominators are
separated from zero on the compact support), yields
                                                     Z W
                                                 1      G(ω)
                                     Is (∞) =                 dω > 0.                              (39)
                                                2π   −W ν − ω

Equivalently the symmetric combination of the ν ± ω denominators arises by integrating the sine
against the even Fourier kernel. Integrability of g also justifies removing damping on the time side.
Therefore T Rbin (T ) → Is (∞)2 /a > 0. This proves sharpness in the power of T , not in the universal
constant. The witness requires 0 < W < ν; for a source with only one energy the time-shifted state
has no information.

Nonuniformity under detuning. In a balanced doublet with physical gap ν + δ, the fixed-source
limiting optimum equals 1/2 at δ = 0 and zero for nonzero sufficiently small δ. At a rectangular
window, the near-resonant Fourier coefficient of the tangent is proportional to e−iδT /2 sinc(δT /2);


                                                      14


the counter-rotating coefficient is O(T −1 ) as δ → 0, and the baseline off-diagonal is also O(T −1 ). A
suitably phased equatorial measurement has retention 14 sinc2 (δT /2) + o(1) as T → ∞ and δT remains
bounded. Thus convergence in Theorem 1 cannot be uniform over arbitrary spectra, even under a
bounded mean spectral offset. The uniform budget bounds below concern the optimized frontier, not
pointwise convergence for varying sources.


6    Mixed sources and finite phase references
The pure-source overlap law grants arbitrary POVMs. A time-translation-invariant measurement
without an independent phase reference has zero Fisher response to any nonzero charge in an exact
periodic or gap-resolved experiment: the trace pairing between an invariant effect and a nonzero-charge
tangent vanishes. This is the standard symmetry restriction [15, 1]. Here we quantify the missing
coherence resource in a finite ladder model, without claiming an implementation-energy budget.
Proposition 1 (Finite-dimensional coherence law). Let ρ = i ai |i⟩⟨i| be the dephased baseline of a
                                                                         P

finite-dimensional periodic source (possibly mixed), on its populated support, with the basis chosen to
diagonalize H and ρ simultaneously. Let A be the raising gap-ν mode of the initial state in that basis.
Then the asymptotically optimal two-quadrature retention is
                                                      X           |Aij |2
                                 rA = min                                    .                         (40)
                                          0≤t≤1
                                                i,j:E −E =ℏν
                                                             taj + (1 − t)ai
                                                    i      j


The expression bounds the per-copy retention at every finite copy number. Terms with zero endpoints are
omitted; on the populated support all denominators are positive. This assertion includes degeneracies
and extends to a finite gap-resolved affine model, but does not assert exact attainability for arbitrary
mixed continuous spectra.

Proof. Positivity of the initial state ensures a null eigenvector of its dephased block is annihilated by
all inter-block coherences. Restrict to its fixed populated support. The finite-dimensional converse in
Sec. 3.2 applies entrywise to any charge-ν matrix A, replacing c by the possibly complex Aij . Each
product tangent changes exactly one site in the eigenbasis, since ν > 0; the spectator probabilities
cancel in the weighted norm. For attainability take the observable of the same charge with entries
Bij = 2Aij /(rA [t∗ aj + (1 − t∗ )ai ]), where t∗ minimizes the displayed function. The unbiasedness
constraints and the identity-weight Holevo objective are precisely those in Sec. 3.2: the charge makes
Tr AB = Tr ρB = 0, and Tr A∗ B = 2. The minimizing derivative (or endpoint sign) gives maximum
quadratic cost 4/rA . If A ̸= 0, the two Hermitian quadratures are independent and the model is
faithful in a neighborhood on its support; Lemma 1 yields Fisher attainability. If A = 0 all scores
vanish. A dephased mixture and a pure superposition can therefore have the same energy law but
different information, as expected.

Proposition 2 (Shared-reference bound and pair-dephased protocol). Consider a finite pure source
ladder with populations pn and a pure reference ladder with populations qj , both in units of ℏν (constant
offsets irrelevant). A single reference is supplied independently of N encoded source excitations; its
phase relative to the prepared source is fixed, and all measurement effects commute with the total
ladder Hamiltonian. Then every joint measurement obeys
                                              X
                              RN ≤ min                  ht (pn qj , pn+1 qj−1 ) =: rSR .               (41)
                                      t
                                           n≥0, j≥1

With a fresh identical reference supplied to each excitation, this value is asymptotically attainable within
the architecture that first dephases each source–reference pair in its total-energy sectors, retaining the

                                                          15


sector labels, and then performs a joint measurement. In this fresh-reference architecture it is the exact
asymptotic limit. The bound for a single shared reference is not asserted attainable.

Proof. For invariant effects, dephasing the input in total energy leaves all measured probabilities
unchanged. At the unmodulated baseline every source factor is diagonal; after total dephasing the
reference is diagonal as well. In the product basis, the raising tangent can connect only a source
index n → n + 1 and a reference index j → j − 1; spectators are unchanged. Rephase the source
and reference eigenvectors so their amplitudes are nonnegative. The two linked populations are pn qj
and pn+1 qj−1 times the product spectator probability, and the squared tangent entry is their product.
Different source sites contribute disjoint ordered matrix entries. The same entrywise completion of
squares as in Sec. 3.2 bounds the total Fisher trace by N times the right side for every t. Minimization
proves the shared-reference bound.
   For fresh references, first dephase each pair in its total ladder index n + j. Within a pair’s marked
total-energy sector the baseline is diagonal and the complex tangent connects successive source indices
(the reference index changes oppositely). This is a finite marked ladder of the type treated in Sec. 3.2.
Its exact asymptotic information is rSR . Any collective POVM on the dephased pair states can be
replaced by its block-diagonal version in the individual pair energies with no change of probabilities;
the resulting POVM commutes with total energy. This supplies an admissible implementation at the
level of POVMs, not a hardware construction. The iid finite-model converse also gives equality of the
architecture’s limiting optimum. It does not bound an architecture that jointly uses many un-dephased
reference systems as a larger resource.

   By joint concavity and homogeneity of ht , summing over reference indices bounds each term by
ht (pn , pn+1 ) (omitted masses can only increase the expression when restored). Summing over source
indices instead bounds it by h1−t (qj−1 , qj ). Hence

                          rSR ≤ min{r(p), r(q)},        rSR ≤ min{mS , mR , 1},                       (42)
              P                   P
where mS =       npn and mR =       jqj and r denotes the unrestricted ladder optimum. An energy
eigenstate reference has no eligible adjacent pair and gives zero. For balanced source and reference
doublets, the only nonzero pair has populations (1/4, 1/4): rSR = 1/4, compared with the unrestricted
source optimum 1/2. A uniform reference on L levels yields exactly (1 − 1/L)r(p) in the fresh-reference
architecture, with mean offset (L − 1)/2. This exposes the missing reference resource explicitly:
increasing source copy number alone cannot bypass the shared-reference upper bound. Preparing,
synchronizing, storing and measuring the references has additional costs not captured by their spectral
offsets.

Shared versus pooled reference resources. The shared-reference bound need not be tight. For a
balanced source doublet and one reference doublet with populations (q0 , q1 ) the exact shared-reference
optimum is q0 q1 /2 for every N . To see this, use the spin-j decomposition of the balanced source
product. Total-energy dephasing leaves disjoint two-dimensional blocks linked by J+ ⊗ |0⟩R ⟨1|R ,
           q singletons. In a block with source magnetic index mj , the tangent magnitude is
and unlinked
     √
2 −N  q0 q1 (j − mj )(j + mj + 1), and the sum of baseline weights is 2−N . For any two-level diagonal
baseline with tangent c|1⟩⟨0|, a rank-one POVM refinement and concavity of xy/(x + y) bound
the Fisher trace by |c|2 /(a0 + a1 ); the equatorial basis attains it. This can be seen by applying
the posterior-state Cauchy–Schwarz bound in each outcome and averaging the two diagonal masses.
Summing the blocks gives RN = q0 q1 Tr(J− J+ )/(N 2N ) = q0 q1 /2. Thus a balanced shared reference
yields 1/8, not the upper bound 1/4; the pair-dephased fresh-reference protocol is only a restricted
architecture.

                                                   16


Proposition 3 (Pooled-reference recovery). In the finite ladder experiment with a pure reference of
                             P √
populations qj , write γ(q) = j qj qj+1 . The optimal invariant and unrestricted source retentions
satisfy
                                  γ(q)2 RNunres    inv
                                                ≤ RN   ≤ RNunres
                                                                 .                             (43)
Pooling K balanced reference doublets gives γ → 1 as K → ∞, uniformly in source copy number
through this inequality.

Proof. The upper bound holds because adjoining a fixed reference and tracing its state against a joint
effect yields an admissible unrestricted source POVM. For the lower bound take any unrestricted
source RPOVM My and the canonical covariant phase POVM ER (dθ) of the reference. The joint
effects US (θ)My US (θ)∗ ⊗ ER (dθ), with both representations in the same phase convention, commute
with total energy by translation covariance of ER . They are positive and sum to the identity. At
the invariant source baseline their probabilities are unchanged; the charge-one complex derivative
is multiplied by the first Fourier coefficient γ(q) of the reference phase law (a conjugation changes
no retention). This proves the lower bound without dephasing individual pairs. If K balanced
reference doublets are pooled coherently, their total-energy populations are binomial (2−K Kj )K
                                                                                                
                                                                                                  j=0
on the symmetric subspace. Their adjacent Hellinger affinity tends to one: the total variation of the
binomial and its shift equals its maximum mass by unimodality, and the Hellinger affinity is at least
one minus this total variation. Thus any K → ∞ recovers the unrestricted collective asymptote as
N → ∞, even K/N → 0, within this ideal invariant-POVM model.

  This is an asymptotic statement about spectral-reference preparation, not a claim of catalytic reuse,
zero implementation cost, or preservation of the reference after readout.


7    Spectral-offset-constrained frontier
For the dimensionless mean spectral-offset budget m = Ē+ /(ℏν) define

                              F(m) =            P max P            min Jt (p).                     (44)
                                       pn ≥0,    pn =1,   npn ≤m    t

Residue aggregation and concavity of ht bound any fixed physical source by F(m). In fact this
is the universal optimized asymptotic frontier, including the supremum over pure sources on the
fixed multiplication Hamiltonian on L2 (R+ , dω), for m > 0. The converse remains valid for source
measures varying with the observation window under the same mean bound. A narrow common residue
wavepacket reproduces any finite ladder at arbitrarily small additional mean energy. Merely having a
Hamiltonian with topologically full spectral support is not sufficient for this lower construction.
Theorem 3 (Structure of the frontier). For 0 ≤ m ≤ 1/2, F(m) = m and the optimal ladder spectrum
is (1 − m, m, 0, . . .). For each finite m > 1/2, the optimizer is unique, has positive populations on
an initial finite consecutive segment, and spends the full budget. The first support transition is at
m = 1/2, with exactly three occupied levels immediately above it. The left and right slopes are
                                                               √
                                   ′     −           ′    +       13 − 2
                                 F (1/2 ) = 1,      F (1/2 ) =           .                         (45)
                                                                   3
At high energy,
                                                              4|a1 |3
                                     lim m2 [1 − F(m)] =              ,                             (46)
                                      m→∞                       27
where a1 is the first negative Airy zero. For the periodic ladder the high-energy converse is uniform in
copy number, and a product phase measurement attains the coefficient even at one copy.

                                                    17


The first support transition is a nondifferentiable point of a concave resource frontier, not a
thermodynamic phase transition. The sharp coefficient 2(|a1 |/3)3/2 = 1.3760835433 . . . is known
in canonical phase-estimation theory [2]; Eq. (46) transfers it to random-time distribution Fisher
information with a uniform collective converse in the periodic model. The proof uses the exact harmonic-
mean deficit identity and a half-line Sobolev compactness argument. For the direct continuum result,
take the long-window/large-copy frontier first before the high-energy limit. No unrestricted joint
high-energy and finite-window scaling is asserted.

7.1   Structure and proof of the frontier
Set Km = {p ≥ 0 :        pn = 1, npn ≤ m} and Jt (p) = n ht (pn , pn+1 ). In residue coordinates,
                      P          P                           P

positive homogeneity and joint concavity of ht imply that summing residue populations before applying
ht can only increase the overlap. The aggregated mean index is no larger than Ē+ /(ℏν). A pure full
ladder realizes any finite distribution p and asymptotically attains its minimum overlap. Truncation
followed by normalization approximates countable distributions uniformly in t (the omitted terms are
bounded by the mass of both endpoints), without increasing the mean. This proves the variational
description for the periodic optimized frontier.

Window-dependent source budgets. For arbitrary µT with mean in angular units at most mν,
take the rectangular convolution QT and condition its Fourier leakage on |X| ≤ δ, with complementary
mass ηT ≤ 4/(πT δ). Bin frequencies with boundaries −δ + nν. The conditioned bin vector has indices
n ≥ 0 and mean at most m + 2δ/ν. It differs from the full bin vector by at most 2ηT in ℓ1 . For each
interior t, the Lipschitz constant of the sum can be taken as Lt = 1/t + 1/(1 − t). Section 3.1 gives

                       RN ≤ Gt (m + 2δ/ν) + 2Lt ηT ,       Gt (m) = max Jt (p).                    (47)
                                                                    p∈Km

Let δ → 0 with T δ → ∞. For m > 0, Gt is continuous by concavity, and minimax below gives
inf t Gt (m) = F(m). At m = 0 the source is supported on the lower edge and cannot encode time. For
the continuum lower bound on L2 (R+ , dω) choose a finite ladder p at budget m′ < m and a normalized
residue wavepacket g supported on [0, w] with w < min(ν, ν(m − m′ )). The pure wavefunction is
               √
ψ(nν + r) = pn g(r) and has mean at most mν. Tracing residue realizes the finite ladder exactly at
every integer-period window. Let m′ ↑ m. This is a supremum over sources, not an assertion that an
absolutely continuous optimizer exists at every m.

Compactness and saddle. The mean bound gives uniform tightness, hence Km is compact in ℓ1 ;
the constraint is closed by lower semicontinuity. For 0 < t < 1, ht is jointly concave, homogeneous and
Lipschitz, with partial derivative bounds 1/t and 1/(1 − t). Thus Jt is continuous in ℓ1 and concave in
p. It is convex in t for each fixed p. Endpoint limits agree with the adopted zero-pair convention. The
infimum of the interior functions is upper semicontinuous and concave; F(m) attains its maximum.
Both F and Gt are nondecreasing concave functions of m. For interior t, ht (x, y) ≤ (1 − t)x + ty
with strict inequality if x ̸= y. Every semibounded probability ladder has Jt < 1 (include a nonzero
boundary or a pair with unequal neighboring populations). Compactness then gives Gt (m) < 1 for
finite m, and F ≤ G1/2 . Uniform distributions over consecutive segments have Jt = 1 − 1/L and mean
(L − 1)/2. Hence both functions approach one as m → ∞; concavity forces strict increase at finite m
and use of the full budget.
   Sion minimax [18] applies with the compact convex Km and convex open interval 0 < t < 1,
yielding F = inf 0<t<1 Gt . For m > 1/2 the infimum is interior. As t ↓ 0, a strictly positive geometric
distribution of mean at most m gives lim inf Gt ≥ 1. As t ↑ 1, doublets with upper weight approaching


                                                  18


min(m, 1) give lim inf Gt ≥ min(m, 1). For 1/2 < m < 1 we have F < m: equality in the tail and
mean bounds forces p = (1 − m, m), whose minimum overlap is 1 − m < m. For m ≥ 1 use F < 1.
Since Gt is lower semicontinuous on the interior, the minimum occurs at an interior t∗ . Every F
optimizer then maximizes Jt∗ , and the pair is a saddle. For m ≤ 1/2 the tail and mean bounds F ≤ m
are attained by (1 − m, m); equality forces that spectrum, including at zero.

Unique finite consecutive support. For a fixed interior t, choose a finite positive supporting
slope γ of Gt at m > 0; positivity follows from strict increase. Its optimizer maximizes Jt (p) − γ npn
                                                                                                   P

over all finite-mean distributions. Compress occupied indices to consecutive integers starting at zero,
preserving their order. Previously adjacent terms remain; closed gaps add nonnegative terms. Any
leading offset or hole decreases the mean strictly, contradicting optimality. Thus the support starts at
zero and has no holes. At occupied indices, variation against site zero yields the gradient condition
                                               2                             2
                                   pn−1                          pn+1
                                                                              
                      gn = t                     + (1 − t)
                             tpn−1 + (1 − t)pn             tpn + (1 − t)pn+1
                         = λ + γn,                                                                   (48)

with the first term absent at zero. These gradients are bounded by 1/t + 1/(1 − t), so the support must
be finite. Equality in the concavity inequality for an adjacent edge with nonzero endpoint pairs requires
those pairs to be proportional (the Hessian has only the radial null direction). If two optimizers have
unequal support lengths, the last occupied-to-empty edge of the shorter vector has one zero endpoint
while the longer vector has both endpoints positive, so the inequality is strict. If the lengths agree,
proportionality propagates along all positive adjacent pairs; normalization then makes the vectors
identical. Strict equality conditions for concavity of ht therefore exclude two distinct optima. This
establishes uniqueness for F at its saddle. For m > 1/2 its support has at least three sites (a doublet
of such mean cannot attain the strictly increasing value above 1/2). The spectrum is not uniform: for
uniform populations on at least three consecutive sites the gradient at the last site is t and that at
the preceding interior site is one, contradicting the positive slope. An unequal positive adjacent pair
makes Jt strictly convex in t, so the minimizing weight is unique as well.

Global certificate. For a positive candidate on 0, . . . , L − 1 with exact normalization and mean,
sufficient conditions are

                     gn = λ + γn (n < L),       γ > 0,    ∂t Jt = 0,   λ + γL ≥ 1/t.                 (49)

For occupied edges, concavity and homogeneity give the linear supporting majorant with the two
endpoint partial derivatives. For the final occupied-to-empty edge and all further edges use ht (x, y) ≤
y/t. The combined coefficients are gn for occupied sites and 1/t for every n ≥ L. The tail condition
ensures that the latter coefficients are bounded by λ + γn, including variations that create previously
empty pairs. Thus Jt (p′ ) ≤ λ + γ np′n ≤ λ + γm = Jt (p) for all feasible competitors. Convexity
                                     P

in t proves the saddle. Necessity of the tail condition at an optimum follows by variation into the
first empty site, whose derivative from the final occupied edge is 1/t. This certificate controls the full
infinite-dimensional feasible set, not merely a truncation.

First transition. Write p = (1 − m + z, m − 2z, z, 0, . . . ) near (m, z) = (1/2, 0). The three gradient
equations reduce to g2 − 2g1 + g0 √  = 0. At the balanced doublet,√    g0 = 1 − t, g1 = t, g2 = 1/t (right
derivative). Therefore t0 = (1 + 13)/6, γ0 = 2t0 − 1 = ( 13 − 2)/3 > 0, λ0 = 1 − t0 . The tail
inequality at the next site n = 3 is strict, with slack γ0 . At the doublet the same majorant works with
equality at site two, providing the supporting upper line of slope γ0 .

                                                     19


In the three-site equations g2 − 2g1 + g0 = 0 and ∂t Jt = 0, all denominators of the two occupied
edges remain positive near the base point. The analytic continuation at z = 0 uses the incoming edge
for g2 . The t derivative of the first equation there is −3 − 1/t20 . The second equation has derivatives 0
in t, −3 − 1/t20 in z, and 2 in m (expand both adjacent fractions). The Jacobian in (t, z) is nonsingular.
The implicit function theorem gives

                              2(m − 1/2)
                         z=              + O((m − 1/2)2 ),            t = t0 + O(m − 1/2).                     (50)
                               3 + 1/t20

For sufficiently small positive m − 1/2 all three populations are positive, t stays interior, and the strict
tail slack and slope remain positive. Equation (49) certifies global optimality on this branch. The
chain rule gives F ′ (m) = γ, since the weight derivative is zero and normalization and mean derivatives
are respectively zero and one. Hence F ′ (1/2+ ) = γ0 , while F ′ (1/2− ) = 1. The later support-transition
hierarchy and monotonicity of support length are not established.

7.2    Single-copy ceiling and sharp high-offset limit
One-copy bound. On a ladder with baseline diagonal pn the pure-source complex tangent is
ρ1/2 V ρ1/2 where V |n⟩ = |n + 1⟩ on a completed ladder (zero-population placeholders carry no score).
After measurement, the posterior operator Xy is the normalized effect weighted by ρ1/2 , with average
                                                               P √
ρ. Its score magnitude squared ry = | Tr V Xy |2 is at most [ n xn xn+1 ]2 for conditional diagonal
xn . For multiple residue ladders, aggregate their conditional diagonals using Cauchy–Schwarz across
                                                                                               P
residues; their mean index is no greater than the physical energy in gap units. Define my = nxn ,
Ty = 1 − x0 . Shift Cauchy–Schwarz gives ry ≤ Ty . Weighted Cauchy–Schwarz also gives
                                                                   
                                      Xxn   X
                           ry ≤                (n + 1)xn+1  ≤ my (1 − Ty /2).                                (51)
                                 n≥0
                                     n + 1   n≥0

Hence ry ≤ my /(1 + my /2). This function is concave and nondecreasing, so Jensen gives R1 ≤
m/(1 + m/2), capped by one. Purification extends the upper bound to mixed states. The trial
population ((1 − m/2)2 , m(1 − m/2), m2 /4) has mean m, and canonical phase readout has retention
 P√
(    pn pn+1 )2 = m(1 − m/2) for small m. Together these bounds establish the low-energy expansion
  ∗
R1 (m) = m − m2 /2 + O(m3 ).

Exact separable spectral-offset frontier. Define the scalar shift optimization
                                                           !2
                                             X                                               X
      g(m) =            P 2sup P                 an an+1        ,   G(m) =         sup
                                                                                    P             wi g(mi ),   (52)
               an ≥0,    an =1,    na2n ≤m                                    wi ≥0,
                                             n                                      P wi =1   i
                                                                             mi ≥0,  wi mi ≤m

where the second supremum is over finite ensembles. Then G is the least concave majorant of g on the
nonnegative half-line; it is bounded, nondecreasing and continuous (also at zero by G ≤ min(1, f )). In
the unrestricted source-optimized periodic problem the optimal one-copy and fully separable per-copy
retentions equal G(m). The same is the universal optimized physical long-window separable frontier,
with the separability convention of Proposition 6.
   Indeed the posterior-state bound above yields ry ≤ g(my ) ≤ G(my ), so Jensen gives R1 ≤ G(m). For
achievability choose any finite ensemble and approximate its amplitudes by finite-support truncations
followed by normalization (the mean cannot increase and the shift overlap converges). Prepare a
                                                                          √
pure source with orthogonal, energy-degenerate marks and amplitudes wi ai,n in each mark. Mark

                                                            20


measurement is parameter independent and gives the corresponding pure ladder with probability wi .
Canonical phase measurement on that ladder gives g(mi ) to arbitrary accuracy. Alternatively the
same ensemble of phase-rotated ladder amplitudes realizes a single unmarked ladder by averaging
its diagonal populations and constructing its posterior POVM by diagonal normalization. Repeating
the one-copy measurement gives the same per-copy retention for every N . Proposition 5 proves the
physical-window upper bound directly for G. The lower construction also embeds in the half-line
multiplication Hamiltonian by narrow disjoint residue packets at arbitrarily small additional offset, as
in Sec. 7.1. This yields a variational equality for the separable architecture, not an assertion that the
un-concavified function g is concave.

Proposition 4 (Support structure of the separate frontier). For m > 0, the amplitude optimization
defining g(m) has a unique nonnegative maximizer, with mean exactly m and strictly positive amplitude
at every ladder index. The function g is real analytic on (0, ∞). The envelope G(m) is attained by an
ensemble of at most two such optimizers (including the vacuum at zero), with mean budget exactly m.
In particular the universal separate optimum can be attained by a source with infinite ladder support,
but not by a bounded-spectrum source at positive finite budget. No assertion that G = g is made.

Proof. Put C = (V + V ∗ )/2 for the unilateral shift V , and let D|n⟩ = n|n⟩. For each ℓ > 0, the
operator C − ℓD has compact resolvent, is bounded above and has a largest eigenvalue e(ℓ). Indeed
D has compact resolvent and C is bounded. Taking absolute values of a maximizing vector cannot
decrease its Rayleigh quotient, since the off-diagonal entries of C are positive. The nonnegative top
eigenvector vℓ is strictly positive: any zero entry forces its neighbors to vanish by the eigenvalue
equation, contradicting normalization. Its eigenspace is one-dimensional because the three-term
recursion and the boundary at index zero determine the vector from its first entry. The top eigenvalue
is isolated and simple, so ordinary analytic perturbation for a common-domain self-adjoint family
gives analytic dependence on ℓ > 0. The eigenvalue derivatives are

               e′ (ℓ) = −⟨vℓ , Dvℓ ⟩ = −m(ℓ),     e′′ (ℓ) = 2⟨z, (e(ℓ) − C + ℓD)−1
                                                                                v⊥
                                                                                   z⟩ > 0,
                                                                                ℓ


where z = (D − m(ℓ))vℓ . The inverse is taken only on the orthogonal complement and is positive
there; z ̸= 0 by strict positivity on the ladder. Thus m(ℓ) is strictly decreasing and analytic. The
vacuum trial gives e(ℓ) ≥ 0, hence m(ℓ) ≤ 1/ℓ. As ℓ ↓ 0, finite-support sine trials show e(ℓ) → 1. If the
means remained bounded, the amplitudes would have a norm-convergent subsequence by mean-tail
tightness; its normalized limit would satisfy ⟨C⟩ = 1, impossible since 1 − ⟨C⟩ = 12 n≥−1 (an+1 − an )2
                                                                                     P

with a−1 = 0. Consequently m(ℓ) ranges continuously from infinity to zero. For the unique ℓ with
m(ℓ) = m, the Rayleigh inequality ⟨C⟩ ≤ e(ℓ) + ℓm proves optimality and uniqueness of vℓ for
the nonnegative amplitude problem. The inverse function theorem and e′′ > 0 give analyticity of
g(m) = (e(ℓ) + ℓm)2 . This is the familiar mean-number constrained canonical-phase variational
operator; the support comparison here concerns its role in the separate and collective random-time
frontiers, not novelty of the phase-state problem itself [2].
R
   To establish attainment of the envelope, allow arbitrary probability laws of budgets x ≥ 0 with
  x dP ≤ m. This set is weakly compact by Markov tightness and lower semicontinuity of the mean.
The function g is bounded and continuous, including at zero by the earlier bound g ≤ f . Therefore a
maximizing law exists. Its value equals the finite-ensemble definition: first truncate its budget variable
from above, then round downward on finite grids and use bounded convergence. This value is below
one because g(x) < 1 for every finite x, and tends to one as m → ∞ by the sine trials. A nondecreasing
concave function with these properties is strictly increasing, so a maximizing law must have mean m.
At any positive m take a supporting affine majorant of G at m. Every maximizing law is concentrated
on the contact set where that affine function equals g, since its mean is m. Either the point m belongs


                                                   21


to the contact set, or there are contact points on each side of m; the appropriate two-point mixture
then attains the same value. The ladder posterior construction realizes this ensemble with canonical
phase measurements. At positive m at least one member has positive mean and infinite support.
Conversely a bounded source law has bounded posterior support in Theorem 2. Aggregating residue
populations gives a finite-support amplitude sequence, whose shift expectation is strictly below the
corresponding g optimum whenever its mean index is positive. If all posterior mean indices vanish,
retention is zero. Integrating the strict inequality and applying G concavity (the mean index never
exceeds the physical budget) rules out a bounded-spectrum maximizer of G(m) > 0.

  For a reproducible stronger energy-matched comparison at m = 1/2, let C = (V +V ∗ )/2, D|n⟩ = n|n⟩.
For ℓ > 0 the identity s2 = max0≤z≤1 (2zs − z 2 ) for 0 ≤ s ≤ 1 implies
                              G(m) ≤ ℓm + sup {λmax (2zC − ℓD) − z 2 }.                                  (53)
                                              0≤z≤1

Here λmax denotes the top of the spectrum. Use ℓ = 29/50, c = 49/500, and grid z = i/100,
i = 0, . . . , 100. A rational certificate for λmax (2zC − ℓD) ≤ z 2 + c at all grid points is as follows. Put
b = z 2 + c and L = 32; the tail starting at index L is bounded below by b + ℓL − 2z > 0. Eliminate
that tail using its inverse-norm bound. The resulting sufficient tridiagonal positivity test is d0 = b,
dn = b + ℓn − z 2 /dn−1 for 1 ≤ n < L, with the final pivot further reduced by z 2 /(b + ℓL − 2z). All
pivots are positive at the 101 rational grid points by direct exact arithmetic. Convexity of the top
eigenvalue as a function of z bounds it between nodes by linear interpolation; interpolation of z 2
overshoots by at most 1/40 000. Consequently
                           G(1/2) ≤ 29/100 + 49/500 + 1/40 000 = 0.388025.                               (54)
The integer amplitude vector (7598, 5933, 2541, 763, 177, 34, 5, 1), normalized in ℓ2 , has mean below 1/2
and retention greater than 0.38730 by direct rational arithmetic. Thus the source-optimized separable
frontier at this budget is tightly bracketed, not merely bounded by 0.4. The collective asymptote is
0.5; its relative improvement is at least 28.85% over the optimal separable architecture. The six-copy
spin–Fourier value exceeds the certified separable ceiling, as verified below.
Proposition 5 (Single-copy ceiling in the physical long-window experiment). For arbitrary semi-
bounded Hamiltonians and pure or mixedR sources, even if the source and POVM vary with the
rectangular integer-period window, assume ωµT (dω) ≤ mν uniformly. Then
                                                                         x
                    lim sup R1 (T, ν) ≤ G(m) ≤ min{1, f (m)}, f (x) =         .            (55)
                      T →∞                                            1 + x/2
Proof. Use the auxiliary register of Sec. 3.1; for one copy let Xy = τy /Py and R1 = y Py | Tr Xy U |2 ,
                                                                                           P

since ϕ = 0. Fix 0 < δ < ν/2 and an integer L ≥ 2. Project the frequency register by P = P[−δ,Lν−δ) ,
and put β = Q(P ⊥ ), wy = Tr Xy P . Replace the score by Tr Xy P U P . Since U − P U P = (1 − P )U +
P U (1 − P ), Cauchy–Schwarz and unitarity show each of the two discarded terms has squared outcome
L2 norm                      ∗                ∗
        √ at most β (use2DD ≤ 1 − P or D D ≤ 1 − P respectively). Thus the score changes by at
most 2 β in outcome L .
   Inside P the frequency bins [−δ + nν, −δ + (n + 1)ν), 0 ≤ n < L, are an exact truncated shift
chain with a possibly infinite-dimensional residue space. For the normalized posterior P Xy P/wy ,
denote the bin populations by xy,n and their mean index by my . The shift expectation is at most
P √
   n xy,n xy,n+1 by Cauchy–Schwarz on adjacent projected factors.    By the shift variational definition
its squared expectation is at most g(my ) ≤ G(my ). With w = y Py wy and a = y Py wy my , the
                                                                   P                  P

squared truncated score norm is therefore at most
                                   X
                                        Py wy2 G(my ) ≤ wG(a/w) ≤ G(a),
                                    y


                                                      22


by concavity, G(0) = 0 and w ≤ 1; the zero-weight case is immediate. The number a is the unconditional
truncated mean bin index of Q. Write Q as the law of Ω + X with independent leakage X ∼ κT . On
|X| ≤ δ, any occupied bin index is at most (Ω + 2δ)/ν. On its complement it is at most L. With
ηT = Pr(|X| > δ) ≤ 4/(πT δ), we have
                                                                      m
                             a ≤ m + 2δ/ν + LηT ,             β≤            + ηT
                                                                   L − 2δ/ν

by Markov’s
      √      inequality
               p        for√the high-energy tail; the low-energy discarded event is impossible on |X| ≤ δ.
Hence R1 ≤ G(a) + 2 β. Let T → ∞ first, then L → ∞ and δ ↓ 0. All estimates were uniform in
the physical source and POVM. The input-information ceiling supplies the cap at one. This avoids
assuming continuity of an optimized Fisher information under infinite-time dephasing.

Uniform collective high-energy converse. For the periodic gap experiment, the t = 1/2 bound
gives RN ≤ J1/2 (p) for every N after residue aggregation, whose mean M = npn ≤ m. Let p−1 = 0,
                                                                         P
      √
an = pn , a−1 = 0. Then exactly

                         X (pn+1 − pn )2             X                                  (an+1 + an )2
 D(p) = 1 − J1/2 (p) =                           =          wn (an+1 − an )2 ,   wn =                   ∈ [1/2, 1]
                         n≥−1
                                2(pn + pn+1 )        n≥−1
                                                                                        2(a2n+1 + a2n )
                                                                                                               (56)

for nonzero pairs. Terms with both entries zero are zero. To establish the sharp leading coefficient,
consider any sequence with M → ∞ and set L = M + 1. If L2 D is unbounded along a subsequence it
cannot lower the finite liminf, so restrict to a subsequence√with bounded L2 D. Form the nonnegative
piecewise-linear interpolation uL (0) = 0, uL ((n + 1)/L) = L an . Direct integration of linear segments
gives             Z                                       Z
                    |u′L |2 = L2
                                   X                                             X
                                    (∆an )2 ≤ 2L2 D,             u2L = 1 − 61    (∆an )2 → 1.                  (57)

By convexity of the square, u2L is bounded by interpolation       of the squared nodal values; the hat
functions have symmetric first moments. Therefore xu2L dx ≤ (M + 1)/L = 1. The sequence is
                                                         R

tight in L2 , bounded in H01 (0, ∞), and has a subsequence converging weakly in H 1 , locally uniformly
(one-dimensional Sobolev equicontinuity) and strongly in L2 (local compactness plus tightness). The
nonnegative limit u has norm one and first moment at most one.
   On any compact interval inside {u > 0},√ nodal values of uL are bounded below uniformly, while their
adjacent differences are at most ∥u′L ∥2 / L. Consequently wn → 1 uniformly on grid cellsR intersecting
that interval. Weak lower semicontinuity on compact subintervals yields lim inf L2 D ≥ u>0 |u′ |2 . To
pass to the positive set, exhaust it by finite unions of compact subintervals; boundary cells can be
handled by working in a slightly larger compact subinterval of the same open set. An absolutely
continuous    Sobolev function has derivative zero almost everywhere on its zero set. Thus the lower
bound is |u′ |2 , with no factor of 1/2 lost from the original weighted identity. Bounded mean cannot
          R

give D → 0: mean compactness in ℓ1 and continuity of J1/2 would produce a normalized distribution
with all adjacent amplitudes equal to the zero boundary value.
   For any normalized admissible u the half-line Dirichlet Schrödinger operator −d2 /dx2 + λx has
ground energy zλ2/3 , z = |a1 |, from the decaying Airy solution. Therefore
                                       Z
                                           |u′ |2 ≥ zλ2/3 − λ    (λ > 0).                                      (58)

The maximum over λ is 4z 3 /27, reached at (2z/3)3 . The corresponding normalized Airy profile
u(x) ∝ Ai((2z/3)x − z) has mean one by differentiating the ground energy or scaling the variational

                                                       23


problem. Hence lim inf M 2 D ≥ 4z 3 /27. If RN → 1, necessarily M → ∞; since m ≥ M and 1−RN ≥ D,
this gives the claimed uniform periodic converse. The same argument bounds F(m) through its exact
variational form. No finite-window high-energy uniform asymptotic is inferred without first taking the
long-window frontier.

Matching witness. Sample the normalized Airy profile on nodes (n + 1)/L and renormalize an .
Smoothness, the Dirichlet boundary and rapid Airy decay give Riemann-sum limits M/L → 1,
L2 (∆an )2 → 4z 3 /27. For a canonical      phase POVM, R1 = S 2 with S =           an an+1 → 1, and
    P                                                                            P
                          2
                                       √                   3/2
1 − R1 = (1 + S) (∆an ) /2. Thus M 1 − R1 → 2(z/3) . Product measurements give the same
                  P

per-copy trace at every N . Choosing a slightly smaller sampling scale than a given large mean budget
and then letting the relative slack vanish extends the witness from a trial sequence to the budget
asymptotic. This proves the leading coefficient, known for average phase estimation [2], in the present
independent random-time Fisher experiment. The proof of the converse, not the numerical Airy trial,
is essential.


8    Simultaneous harmonic attainability
For distinct positive harmonics K of a common base frequency ν0 use a latent law with the sum
of their cosine and sine perturbations; a sufficiently small open parameter neighborhood preserves
positivity. Each input block has trace one. In a finite marked ladder use Ak = cj,n,k |j, n + k⟩⟨j, n|
                                                                                  P

and rk = mint c2j,n,k /[taj,n + (1 − t)aj,n+k ]. For each active gap take the observable Bk of Eq. (18)
                P

with the corresponding gap, coefficients and minimizing weight. Orthogonality of distinct charges at
diagonal ρ makes all cross-gap trace pairings of Hermitian quadratures zero. Hence the observables
meet the joint unbiasedness constraints, and Zab = Tr ρXa Xb is block diagonal. The identity-weight
                         P
Holevo witness has cost k 4/rk .
   Apply Lemma 1 to the finite joint affine model on its fixed support. The nonzero gap tangents are
linearly independent by orthogonality of distinct charges and real and imaginary parts; the latent
axial scores are bounded, centered, and of variance 1/2. After local recentering and inverse-derivative
correction, the covariance trace tends to at most the witness cost. For each two-component submodel
the classical Cramér–Rao bound gives a trace of its estimator covariance block at least 4/RN (k) (even
if other coordinates are regarded as known). Summing and applying RN (k) ≤ rk gives total trace at
least k 4/rk . Equality in the limit forces RN (k) → rk for each active gap. Zero tangents have zero
      P

information. A known, uniformly random phase rotation with the chosen angle retained in the record
can isotropize each quadrature block and cancel cross-gap FI terms without changing block traces.
   For a countable periodic ladder, truncate and flag the complement; lost overlap is uniformly bounded
by the omitted endpoint probabilities. A diagonal sequence of truncations and copy numbers approaches
every integer harmonic simultaneously. For finite mean, the tail domination RN (k) ≤ n≥k pn justifies
                                                                                        P

summing the limiting values. In particular for nonincreasing populations pn , each Jt is nonincreasing in
            P
t and rk = n≥k pn ; the all-harmonic sum reaches the mean index asymptotically.
                                                                        R p
                                                                                     For general spectral
measures, the residue compression of Sec. 3.2 at base ν0 gives cj,n,k = Cj fn fn+k dη for every gap in
a finite commensurate set. Apply the same Fatou/minimizer argument to each gap with a common
truncation and partition. Thus one sequence attains the commensurate optima jointly as M, N → ∞
for integer-period windows. This does not establish a common continuum-band measurement or
arbitrary incommensurate simultaneous attainment.


                                                   24


9    Measurement-architecture separation
Single-copy positive definiteness and its limits. At the uniform baseline, R1 (k) = E|E(eikθ |Y )|2 .
Draw two independent phases from the conditional law given Y ; their difference, averaged over Y , is a
symmetric probability measure on the circle with Fourier coefficients R1 (k). Thus the sequence with
R1 (0) = 1, R1 (−k) = R1 (k) is positive definite. For finite spectral support its finite Fourier symbol is
nonnegative: otherwise alternating or phase-weighted finite-vector Toeplitz quadratic forms would
become negative as their lengths grow. This normalization at zero is conventional, not the actual
zero-frequency Fisher trace.
  For p = (1, 1, 3, 2)/7, J1,t = [1+3/(3−2t)+6/(2+t)]/7 is minimized at t = 1/3, giving 34/49. At gaps
two and three the lower paired populations are no larger than the upper ones, so the minima are at t = 0,
giving 2/7 and 1/7. The collective normalized symbol at π is 1 − 2(34/49) + 2(2/7) − 2(1/7) = −5/49.
A Toeplitz matrix of size L ≥ 4 has alternating-vector normalized Rayleigh quotient −5/49 + 54/(49L),
negative at L = 11. This implies violation at sufficiently large finite copy number for the simultaneous
collective sequence, but not a witness against arbitrary coarse-grained separable measurements.

Exact classical counterexample. For uniform four-level populations, each independent Fourier-
basis outcome q = 0, 1, 2, 3 is equally likely at the baseline. Its complex score at gap k = 1, 2, 3
is (4 − k)eikπq/2 /4 with a fixed choice of Fourier phase sign. Put x + iy = eiπq/2 and a = x + y,
b = x − y; a, b are independent uniform signs. Keep only A =
                                                                  P           P
                                                                     ai , B =   bi . These determine
the first and third complex score sums; their squared unit-score expectation is N . The second score
                               P
sum is proportional to H = ai bi . Conditional exchangeability and independence of the two sign
sequences give E(H|A, B) = AB/N , with squared expectation one. The compressed normalized traces
are therefore (9/16, 1/(4N ), 1/16). Their Fourier symbol at π is −1/4 + 1/(2N ) < 0 when N > 2,
despite entirely separate measurements followed by classical data reduction. At N = 3, a size-15
alternating-vector Toeplitz Rayleigh quotient is −1/180. Accordingly normalized Toeplitz negativity
alone cannot certify nonseparability.

Proposition 6 (Separable domination). For a finite-dimensional iid fixed-support model, any finite-
outcome fully separable POVM admits a single-copy POVM with FN /N ⪯ F1 . Consequently scalar
single-copy ceilings hold for separable effects and arbitrary outcome partitions.

Proof of domination. Let the finite-dimensional iid model have baseline ρ faithful on its fixed
support and traceless Hermitian derivatives Da . For a finite-outcome separable POVM refine every
                                           N
effect into finitely many products My = i Ay,i of positive factors. Refinement can only increase the
                                               Q
Fisher matrix. Write qy,i = Tr ρAy,i , Py = i qy,i and local score sy,i,a = Tr Da Ay,i /qy,i for nonzero
factors. The refined score is i sy,i,a . For i ̸= j, completeness gives
                              P

                                         "                                          #
                  X                                                           X
                       Py sy,i,a sy,j,b = Tr (Da on i) ⊗ (Db on j) ⊗ ρother       My = 0.                (59)
                   y                                                          y

                              (i)       Q                                                     P    (i)
Define single-copy POVMs Ey = Ay,i j̸=i qy,j ; partial expectation of completeness proves y Ey = I.
Each has baseline probability Py and local score sy,i,a . Hence the refined Fisher matrix is exactly
P       (i)                                     (i)
  i F (E ). The POVM with labeled effects Ey /N gives its average and dominates FN /N in Loewner
order. This is a finite-dimensional product-effect refinement argument related to Ref. [3]. For
nonfaithful states with fixed support, compress locally to that support. For arbitrary outcomes, apply
the result to finite partitions with separable effects and take the limiting Fisher traces in the finitely
many relevant directions. No existence of a limiting dominating POVM for a general measurable

                                                     25


outcome space is needed for the scalar inequalities. For the scalar energy-matched comparison we
can extend the conclusion to the following precise infinite-dimensional definition: each effect on a
finite measurable partition lies in the weak-operator closure of the cone of finite sums of positive
product effects. To see this, choose increasing finite-rank projections Pd → I strongly, containing a
fixed unit vector e. The finite compression channel Cd (ρ) = Pd ρPd + Tr[(1 − Pd )ρ]|f ⟩⟨f | uses a flag f .
Decode the flag to e and the retained block isometrically into the original space. The composition
tends to the identity in trace norm on every trace-class operator, including all tangent operators
(by finite-rank approximation and uniform boundedness). The local decoder adjoints are completely
positive and normal, and therefore map product positive operators to product positive operators and
preserve their finite sums. On the finite-dimensional compressed space, weak limits of such sums
remain separable since the trace-normalized separable set is compact. Normality of these finite-output
compression maps follows directly from their finite-rank matrix elements, so the asserted weak-limit
passage is valid. Hence the decoded measurement on N compressed iid states is separable. Its per-copy
scalar Fisher information is bounded by the single-copy optimum of the compressed model, itself
bounded by the original single-copy optimum by pullback. At fixed N , probabilities and derivatives
for every finite outcome partition converge; terms with positive limiting baseline probability converge,
and the nonnegative remaining terms cannot reduce the lower limit. Taking the supremum over
partitions proves the same scalar bound for the original record. This argument does not assert an
infinite-dimensional dominating POVM, nor does it require uniform convergence in N . Because the
bound holds for each N with the same ceiling, Proposition 5 also bounds the long-window separable
supremum under this definition.

Robust harmonic witness. A dominating single-copy spectrum Uk for the calibrated four-level
source satisfies U1 + U3 ≤ 1/2 + U2 ≤ 11/14, using the nonnegative Fourier symbol and the paired-mass
bound U2 ≤ 2/7. Thus all separable records have RN (1) + RN (3) ≤ 11/14, independent of any loss of
second-harmonic information in the observed record. The attainable collective value 41/49 exceeds
this ceiling by 5/98. More generally for finite-band sources with cutoff K, the sum of odd retentions is
at most 1/2 plus the sum of source-certified even-harmonic ceilings. This uses positive weights on the
measured harmonics and is preserved by classical coarse graining. The witness assumes a known iid
source and the specified local statistical model; it is not device independent.

Explicit finite-copy witness at fixed energy. For the balanced doublet, ρ = I/2 and AN =
 1/2     1/2
ρN J+ ρN , where J+ = i |1⟩i ⟨0|. Resolve the total spin j and its multiplicity label, then measure
                         P

the Fourier basis of the ordered Jz eigenvectors in that irreducible space. The posterior state
equals its rank-one effect   because the baseline is maximally mixed. The magnitude of ⟨J+ ⟩ is
              −1 P2j−1 p
aj = (2j + 1)     ℓ=0     (2j − ℓ)(ℓ + 1), independent of the Fourier phase. With spin multiplicities
         N        N    
dj = N/2−j   − N/2−j−1     and out-of-range binomials zero, summing baseline probabilities gives the
explicit formula
                                                 " P2j−1 p                  #2
                                 1 X (2j + 1)dj      ℓ=0    (2j − ℓ)(ℓ + 1)
                        RN =                                                   .                 (60)
                                N j        2N              2j + 1

For this calibrated doublet the separate-readout ceiling is 1/4: any conditional qubit state has off-
diagonal modulus at most 1/2, so R1 ≤ 1/4, attainable by an equatorial basis. The formula gives
R2 = 1/3, a 33 1/3% relative improvement at the same source. The stronger offset-matched comparison
allows every source obeying the same mean spectral offset, not just this doublet. At N = 6 the
displayed spin sum√ exceeds
                         √ the sharpened separate ceiling 0.388025. In the unsquared sums replace
each square root d by ⌊ 1012 d⌋/106 , then square and sum with the exact spin weights. This gives


                                                    26


the strict rational certificate
                                                           17 530 466 328 419
                                                    R6 ≥                      > 0.39130 > 0.388025.                                          (61)
                                                           44 800 000 000 000
The construction is sufficient, not asserted optimal or minimal. No implementation cost or experimental
hardware is included.
                                   (a)                                                       (b)
                             0.5                           Collective optimum         0.50
                                                           Separable optimum
  Retention per excitation


                             0.4                           Time tagging
                                                                                      0.45


                             0.3                                                      0.40


                                                                                      0.35               6 copies
                             0.2

                                                                                      0.30                          Spin–Fourier POVM
                             0.1
                                                                                                                    Offset-matched ceiling
                                                                                      0.25                          Collective limit
                             0.0
                                0.5      0.6     0.7      0.8     0.9           1.0                5     10     15     20      25            30
                                           Modulation frequency ν/W                                    Number of source copies


Figure 2: (a) Exact long-window hierarchy for a pure flat spectral band and target modulation
frequency in (W/2, W ); the collective value additionally requires many copies. (b) Calculated spin–
Fourier measurement retention for a balanced doublet; six copies exceed the sharpened offset-matched
separable ceiling. No experimental data are shown.


10                            Discussion and scope
The central operational results are the weighted-overlap collective limit and the squared-affinity-
envelope separate limit for independently encoded pure excitations. They distinguish a conventional
transfer function, the best separate readout, and the best collective readout on the same spectral
measure. The geometric-ray classification identifies exactly when the last two architectures agree, with
bounded-spectrum separation and geometric-mixture tail saturation as special cases. The collective-to-
separate ratio is at most two for the two-quadrature trace, even when the gain over conventional timing
is much larger. The finite-support collective optimum and infinite-support separate optimum also
make the spectral-offset resource tradeoff structurally distinct. Spectral offset alone is insufficient to
determine the information of a fixed source: spectral alignment, coherence, and the available reference
all matter. The finite-window converse is uniform in the number of source copies. Attainability is
asymptotic for general spectra, with an explicit finite compression and collective Gaussian-instrument
construction but without general rates in copy number. Simultaneous attainment has been established
for finite commensurate sets, not for arbitrary incommensurate sets or a single uncountable-band
optimum. The sharp asymptotic coefficient, known in canonical phase estimation, is recovered here
using a uniform collective converse, and the support transition describes a variational optimum, not
a material phase transition. The mixed-state and reference formulas are exact only in their stated
finite-dimensional regimes.
   The budget used here is a mean spectral offset above a lower edge on the participating subspace. In
optics the carrier energy above vacuum may be much larger than this offset; the low-offset doublet

                                                                                 27


regime is a spectrally narrow source designed for a known modulation gap. Detector quantum
memories, timing synchronization and collective control are not costed by this resource measure.
Reference-limited formulas quantify one aspect of measurement coherence but do not establish a
total-work bound. Parameter-independent processing preserves converses but may destroy attainability.
For example, an independent compound-Poisson source with parameter-independent mean count
N̄ > 0 has the labeled-event state n≥0 Pr(N = n)ρ⊗n
                                       L
                                                          ϵ . Revealing the count can only increase
Fisher information; conditioning on it and applying the uniform finite-window converse gives a total
Fisher trace at most N̄ mint Ht (QT,ν , QT ). Dividing by the latent trace N̄ gives the same normalized
ceiling. Any parameter-independent CPTP map from this independent event register to an optical
field and detector record preserves it by POVM pullback. This conditional physical statement does
not assume a universal channel for arbitrary bosonic preparations, nor does it assert equality after loss
of labels. The unmodulated baseline, independent encoding and pure-state cyclic representation are
substantive assumptions. Arbitrary parameter-dependent waveform synthesis (including infinitesimal
sideband displacements with only second-order added energy), correlated preparations and global
finite-amplitude estimation risk are outside these results.

Reproducibility and disclosure. The article includes the proofs of its results, with a direct
collective attainability construction for the finite compressed models. The examples are theoretical
calculations; no experimental data were collected. AI tools assisted the mathematical exploration,
numerical checking and manuscript preparation.


References
 [1] I. Marvian and R. W. Spekkens, Modes of asymmetry: The application of harmonic analysis to
     symmetric quantum dynamics and quantum reference frames, Phys. Rev. A 90, 062110 (2014),
     doi:10.1103/PhysRevA.90.062110.
 [2] D. W. Berry, M. J. W. Hall, M. Zwierz, and H. M. Wiseman, Optimal Heisenberg-style bounds
     for the average performance of arbitrary phase estimates, Phys. Rev. A 86, 053813 (2012),
     doi:10.1103/PhysRevA.86.053813.
 [3] R. D. Gill and S. Massar, State estimation for large ensembles, Phys. Rev. A 61, 042312 (2000),
     doi:10.1103/PhysRevA.61.042312.
 [4] M. D. Vidrighin et al., Joint estimation of phase and phase diffusion for quantum metrology, Nat.
     Commun. 5, 3532 (2014), doi:10.1038/ncomms4532.
 [5] K. Yamagata, Maximum logarithmic derivative bound on quantum state estimation as a dual of
     the Holevo bound, J. Math. Phys. 62, 062203 (2021), arXiv:2106.06294.
 [6] K. Yamagata, A. Fujiwara, and R. D. Gill, Quantum local asymptotic normality based on a new
     quantum likelihood ratio, Ann. Statist. 41, 2197–2217 (2013), doi:10.1214/13-AOS1147.
 [7] A. S. Holevo, Probabilistic and Statistical Aspects of Quantum Theory (North-Holland,
     Amsterdam, 1982).
 [8] J. Kahn and M. Guţă, Local asymptotic normality for finite dimensional quantum systems,
     Commun. Math. Phys. 289, 597–652 (2009), arXiv:0804.3876.
 [9] Y. Yang, G. Chiribella, and M. Hayashi, Attaining the ultimate precision limit in quantum state
     estimation, Commun. Math. Phys. 368, 223–293 (2019), doi:10.1007/s00220-019-03433-4.
[10] D. Petz, Monotone metrics on matrix spaces, Linear Algebra Appl. 244, 81–96 (1996),
     doi:10.1016/0024-3795(94)00211-8.


                                                   28


[11] R. Demkowicz-Dobrzański, W. Górecki, and M. Guţă, Multi-parameter estimation beyond
     quantum Fisher information, J. Phys. A: Math. Theor. 53, 363001 (2020),
     doi:10.1088/1751-8121/ab8ef3.
[12] L. O. Conlon, J. Suzuki, P. K. Lam, and S. M. Assad, Efficient computation of the
     Nagaoka–Hayashi bound for multiparameter estimation with separable measurements, npj
     Quantum Inf. 7, 110 (2021), doi:10.1038/s41534-021-00414-1.
[13] L. O. Conlon et al., Approaching optimal entangling collective measurements on quantum
     computing platforms, Nat. Phys. 19, 351–357 (2023), doi:10.1038/s41567-022-01875-7.
[14] M. Tsang, H. M. Wiseman, and C. M. Caves, Fundamental quantum limit to waveform
     estimation, Phys. Rev. Lett. 106, 090401 (2011), doi:10.1103/PhysRevLett.106.090401.
[15] S. D. Bartlett, T. Rudolph, and R. W. Spekkens, Reference frames, superselection rules, and
     quantum information, Rev. Mod. Phys. 79, 555–609 (2007), doi:10.1103/RevModPhys.79.555.
[16] M. D. Reid and R. C. Williamson, Information, divergence and risk for binary experiments, J.
     Mach. Learn. Res. 12, 731–817 (2011).
[17] M. Hayashi and K. Matsumoto, Asymptotic performance of optimal state estimation in qubit
     system, J. Math. Phys. 49, 102101 (2008), arXiv:quant-ph/0411073.
[18] M. Sion, On general minimax theorems, Pacific J. Math. 8, 171–176 (1958),
     doi:10.2140/pjm.1958.8.171.
[19] L. Gong, A. Zhang, M. Ghosh Dastidar, A. Duplinskii, and A. I. Lvovsky, Passive imaging with
     quantum advantage, arXiv:2605.05961 (2026).
[20] M. Tsang, F. Albarelli, and A. Datta, Quantum semiparametric estimation, Phys. Rev. X 10,
     031023 (2020), doi:10.1103/PhysRevX.10.031023.
[21] M. Tsang, Semiparametric estimation for incoherent optical imaging, Phys. Rev. Research 1,
     033006 (2019), doi:10.1103/PhysRevResearch.1.033006.
[22] M. Tsang, Unified theory of classical and quantum semiparametric efficiency, arXiv:2607.21524
     (2026).
[23] N. Ning, Constructive finite-sample collective quantum inference, arXiv:2611.36341 (2026).


                                               29

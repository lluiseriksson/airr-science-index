# Finite-Size Scaling of Petz Recovery and Conditional Mutual Information Lengths in the Transverse-Field Ising Model: Thermal Saturation, Z2 Tunneling Crossover, and Exact Conformal Collapse

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-0MHWPSFFX696C8KW/](https://airr.science/papers/ARR-2026-0MHWPSFFX696C8KW/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-0MHWPSFFX696C8KW/ARR-2026-0MHWPSFFX696C8KW-v2.pdf](https://airr.science/papers/ARR-2026-0MHWPSFFX696C8KW/ARR-2026-0MHWPSFFX696C8KW-v2.pdf)
- **AIRR Identifier:** `ARR-2026-0MHWPSFFX696C8KW` (`v2`) · **Date:** `2026-12-08` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Quantum Physics
- **Keywords:** transverse-field Ising model, Petz recovery map, conditional mutual information, finite-size scaling, Jordan-Wigner Majorana fermions, Z2 tunneling crossover, conformal field theory, Lean 4 verification, zero-float verification
- **AIRR-RATING-1.4 Screening:** 6.20/10 (6★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20260mhwpsffx696c8kw.v2](https://n2t.net/ark:/77985/a1arr20260mhwpsffx696c8kw.v2)

## How to Cite

> Lluis Eriksson (2026). Finite-Size Scaling of Petz Recovery and Conditional Mutual Information Lengths in the Transverse-Field Ising Model: Thermal Saturation, Z2 Tunneling Crossover, and Exact Conformal Collapse. AIRR.SCIENCE, ARR-2026-0MHWPSFFX696C8KW (v2). https://airr.science/papers/ARR-2026-0MHWPSFFX696C8KW/

```bibtex
@article{arr_2026_0mhwpsffx696c8kw,
  author  = {Lluis Eriksson},
  title   = {{Finite-Size Scaling of Petz Recovery and Conditional Mutual Information Lengths in the Transverse-Field Ising Model: Thermal Saturation, Z2 Tunneling Crossover, and Exact Conformal Collapse}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-0MHWPSFFX696C8KW (v2)},
  url     = {https://airr.science/papers/ARR-2026-0MHWPSFFX696C8KW/},
}
```

## Abstract

Version 1 of this record (ARR-2026-0MHWPSFFX696C8KW v1) studied an operational Petz recovery distance d_eff^Petz(eps; N) in the open transverse-field Ising chain (TFIM) at fixed inverse temperature beta = 12 with remainder tripartitions |A| = 2, |C| = N - 2 - w over the sub-octave window N in {9, 10, 11, 12}, reporting threshold-dependent apparent exponents kappa(3e-3) ~ 0.44 and kappa(5e-3) ~ 0.26, an anomalous off-critical baseline drop at h_x = 0.80 (4.66 -> 4.54 between N=9 and N=10), and a threshold-dependent pseudocritical peak drift nu_eff. In this second version we resolve all three phenomena analytically, formally, and computationally across five octaves (N in [8, 256]), explicitly distinguishing direct CPTP Petz infidelity E_rec = 1 - F (N <= 10 Spin-ED and N=3 zero-float) from the conditional mutual information (CMI) recovery length d_eff^CMI bounding Petz from above via the JRSWW inequality (N in [12, 256]). First, full Spin-ED reproduces v1's N=9 CPTP Petz peak (5.7266 vs. 5.7280 at eps = 3e-3) and baselines, and directly reproduces the N=9->10 off-critical drop at eps = 5e-3 (4.6552 -> 4.5406 vs. v1's 4.66 -> 4.54). An AST-audited pure-stdlib zero-float rational/interval certificate (ZERO_FLOAT_AST_CLEAN, Sylvester LDL^T + Temple 12-digit enclosures + Davis-Kahan-propagated explicit 8x8 CPTP Petz + 24/24 red-team mutation tests) proves that at h_x = 0.80, beta = 12, the Z2 tunneling ratio beta*Delta_tun(N) crosses unity strictly between N=9 (1.2225) and N=10 (0.9628), raising the ground-doublet odd-parity weight p_- from 0.1733 (N=8) to 0.3533 (N=12). Second, Jordan-Wigner Majorana covariance calculations (cross-checked against Spin-ED to |dI| <= 2.15e-14 and |dDelta_tun| <= 5.27e-15) refute asymptotic power-law scaling at fixed beta = 12: over N = 12 -> 256, d_rem^CMI(3e-3) saturates to 13.97053 and d_f2^CMI(3e-3) to 10.73081 with |kappa_loc(N)| < 3e-11 for N >= 128, governed by xi_th = 3.7735 ~ beta/pi = 3.8197 (half the covariance length xi_G = 2*beta/pi), forcing d_eff^Petz to saturate via JRSWW; even at T = 0, fixed-block (|A|=|C|=2) CMI decays algebraically (w^-1.601 edge, w^-1.702 bulk on w in [6,24]), saturating to finite N-independent constants. Third, conformal proportional tripartitions |A|=|C|=N/16 with exact first-crossing evaluation achieve 100% uncensored critical crossings and interior peaks across N in [16, 256] for T=0, beta=N, and beta=0.5N, yielding universal threshold-independent kappa_crit in [0.972, 0.991], kappa_peak in [0.961, 0.993], sub-grid peak-shift exponents nu_eff = 0.983 (T=0, nu_loc = 0.992), 1.042 (beta=N, nu_loc = 1.018), and 1.081 (beta=0.5N) recovering 1D Ising nu = 1, and full FSS collapse on u = (h_x - 1)N in [-6, 4] to 4.23e-3 (T=0), 2.88e-3 (beta=N), and 1.96e-3 (beta=0.5N). Eighteen supporting theorems are machine-checked in standalone Mathlib-free Lean 4.36.0 (-DwarningAsError=true, 0 sorry).

## Full Text

# Finite-Size Scaling of Petz Recovery and Conditional Mutual Information Lengths in the Transverse-Field Ising Model: Thermal Saturation, Z2 Tunneling Crossover, and Exact Conformal Collapse

Author: Lluis Eriksson (Independent Researcher, Östersund, Sweden)
Record: ARR-2026-0MHWPSFFX696C8KW v2

Version~1 of this record (ARR-2026-0MHWPSFFX696C8KW v1) studied an operational Petz recovery distance $ ( ; N)$ in the open transverse-field Ising chain (TFIM) at fixed inverse temperature $ = 12$ with remainder tripartitions $|A| = 2$, $|C| = N - 2 - w$ over the sub-octave window $N \9, 10, 11, 12\$, reporting threshold-dependent apparent exponents $ (3 10^-3) 0.44$ and $ (5 10^-3) 0.26$, an anomalous off-critical baseline drop at $h_x = 0.80$ ($4.66 4.54$ between $N=9$ and $N=10$), and a threshold-dependent pseudocritical peak drift $ _ eff$. In this second version we resolve all three phenomena analytically, formally, and computationally across five octaves ($N [8, 256]$), explicitly distinguishing direct CPTP Petz infidelity $ = 1 - F$ ($N 10$ Spin-ED and $N=3$ zero-float) from the conditional mutual information (CMI) recovery length $ $ bounding Petz from above via the JRSWW inequality ($N [12, 256]$). First, full-Hilbert-space Spin-ED reproduces v1's $N=9$ CPTP Petz peak ($5.7266$ vs.\ $5.7280$ at $ = 3 10^-3$) and baselines, and directly reproduces the $N=9 10$ off-critical drop at $ = 5 10^-3$ ($4.6552 4.5406$ vs.\ v1's $4.66 4.54$). An AST-audited pure-stdlib zero-float rational/interval certificate (ZERO\_FLOAT\_AST\_CLEAN, Sylvester $LDL^ $ + Temple 12-digit enclosures + Davis--Kahan-propagated $8 8$ CPTP Petz + 24/24 red-team mutation tests) proves that at $h_x = 0.80, = 12$, the $ Z_2$ tunneling ratio $ (N)$ crosses unity strictly between $N=9$ ($1.2225$) and $N=10$ ($0.9628$), raising the ground-doublet odd-parity weight $p_-$ from $0.1733$ ($N=8$) to $0.3533$ ($N=12$) and explaining v1's off-critical baseline drop. Second, Jordan--Wigner Majorana covariance calculations---cross-checked against full Spin-ED to $| I| 2.15 10^-14$ and $| | 5.27 10^-15$---refute asymptotic power-law scaling at fixed $ = 12$: over $N = 12 256$, $d_ rem^ CMI(3 10^-3)$ saturates to $13.97053$ and $d_ f2^ CMI(3 10^-3)$ to $10.73081$ with $| _ loc(N)| < 3 10^-11$ for $N 128$, governed by the thermal CMI decay length $ = 3.7735 / = 3.8197$ (half the covariance length $ _G = 2 / $), which by JRSWW also forces $ $ to saturate. Even at $T = 0$, fixed-block ($|A| = |C| = 2$) CMI decays algebraically ($I(w) w^-1.601$ edge, $w^-1.702$ bulk on $w [6, 24]$), forcing $N$-independent saturation. Third, adopting conformal proportional tripartitions $|A| = |C| = N/16$ removes geometric confounding and fixed-block saturation: using the exact first-crossing definition, every critical crossing and every interior peak across $N [16, 256]$ is 100\% uncensored in all three scaling regimes ($T=0$, $ = N$, $ = 0.5N$), yielding universal threshold-independent CMI exponents $ _ crit [0.972, 0.991]$ and $ _ peak [0.961, 0.993]$, sub-grid peak-shift exponents $ _ eff = 0.983$ ($T=0$; local $128 256$: $ _ loc = 0.992$), $1.042$ ($ =N$; $ _ loc = 1.018$), and $1.081$ ($ =0.5N$) recovering exact 1D Ising $ = 1$, and full FSS data collapse of $ /N$ versus $u = (h_x - 1)N [-6, 4]$ to $4.23 10^-3$ ($T=0$), $2.88 10^-3$ ($ =N$), and $1.96 10^-3$ ($ =0.5N$). Eighteen supporting structural, Jordan--Wigner, and finite-matrix theorems are machine-checked in standalone Mathlib-free Lean~4.36.0 (-DwarningAsError=true, 0 sorry).

## Introduction and Forensic Resolution of Version~1

Quantum Markov recovery---quantified by the Petz recovery map~ and bounded universally by the conditional mutual information (CMI) $I(A:C B)$ via the Fawzi--Renner and Junge--Renner--Sutter--Wilde--Winter (JRSWW) inequalities~---provides an operational probe of long-range entanglement and thermal screening across quantum phase transitions. In Version~1 of this record (ARR-2026-0MHWPSFFX696C8KW v1, originally archived as ai.vixra:2601.0040~), an operational Petz recovery length $ ( ; N)$ was extracted from exact diagonalization (ED) of the open transverse-field Ising model (TFIM) at $h_z = 0$, fixed inverse temperature $ = 12$, and remainder tripartitions $|A| = 2$, $|C| = N - 2 - w$ over $N \9, 10, 11, 12\$. Version~1 reported descriptive power-law summaries $ ( ; N) N^ ( )$ with $ (3 10^-3) 0.44$ and $ (5 10^-3) 0.26$, an unexplained drop in the off-critical baseline at $h_x = 0.80$ between $N=9$ and $N=10$ ($4.66 4.54$ at $ = 5 10^-3$), and a threshold-dependent peak drift $ _ eff$ extracted on a coarse $h_x$-grid of spacing $ h_x = 0.01$. While v1's archival notes already flagged sub-octave functional-form indistinguishability and $|C|$-growth confounding as caveats, neither the underlying physical mechanisms nor the true asymptotic scaling could be established within $N 12$.

In this v2 release, we resolve all v1 open questions completely without silently overwriting v1's record, while maintaining a strict separation between direct CPTP Petz evaluation ($N 10$) and the JRSWW CMI upper-envelope length $ $ ($N [12, 256]$):

 Exact Spin-ED forensic reproduction and $ Z_2$ doublet crossover: Full $2^N$-dimensional Spin-ED CPTP Petz calculations reproduce v1's $N=9$ numbers to $0.02\%$ ($5.7266$ vs.\ $5.7280$ at $ = 3 10^-3$; baselines $5.3050$ vs.\ $5.31$ and $4.6552$ vs.\ $4.66$) and directly reproduce v1's Remark~3.1 $N=9 10$ off-critical drop ($4.6552 4.5406$ vs.\ $4.66 4.54$ at $ = 5 10^-3$). We prove analytically and certify without floats that at $h_x = 0.80, = 12$, the lowest Jordan--Wigner tunneling gap $ (N) = 2 _0(N)$ crosses the thermal energy scale ($ = 1$) strictly between $N=9$ ($ = 1.2225$) and $N=10$ ($ = 0.9628$). The resulting rise in the two-level ground-doublet odd-parity weight $p_- = (1 + e^ )^-1$ from $0.1733$ ($N=8$) to $0.3533$ ($N=12$) decoheres the ferromagnetic $ Z_2$ cat state, explaining v1's off-critical baseline drop.
 Five-octave refutation of fixed-$ $ power-law scaling and fixed-block $T=0$ saturation: Leveraging the exact Jordan--Wigner reduction to free Majorana fermions~---audited against full Spin-ED at $N = 8, 10$ to $| I| 2.15 10^-14$---we extend the CMI recovery-length benchmark to $N = 256$. At fixed $ = 12, h_x = 1.0$, $ ( ; N)$ saturates completely ($d_ rem^ CMI(3 10^-3) 13.97053$, $d_ f2^ CMI(3 10^-3) 10.73081$, $| _ loc(N)| < 3 10^-11$ for $N 128$) with asymptotic exponential CMI decay length $ = 3.7735 / = 3.8197$. Because JRSWW bounds $ 1 - e^-I I$, this saturation rigorously forces $ ( ; N)$ to saturate as well. Even at $T = 0$, fixed-block ($|A| = |C| = 2$) CMI decays algebraically ($I(w) w^-1.601$ edge, $w^-1.702$ bulk on $w [6, 24]$), forcing $N$-independent saturation.
 Uncensored conformal proportional-block CMI FSS recovering $ = 1$ and $ = 1$: Scaling block lengths proportionally to system size ($|A| = |C| = N/16$, $w_ = 7N/8$) eliminates geometric confounding and fixed-block saturation. Using the exact first-crossing definition~ (which avoids a pure-chain boundary rebound in $I(w)$ as $w w_ $ at $T=0, h_x < 1$), every critical crossing and every interior peak across $N \16, 32, 48, 64, 96, 128, 192, 256\$ is 100\% uncensored across $T=0$, $ = N$, and $ = 0.5N$, giving universal threshold-independent $ _ crit [0.972, 0.991]$, $ _ peak [0.961, 0.993]$, sub-grid peak-shift exponents $ _ eff = 0.983$ ($T=0$; $ _ loc = 0.992$), $1.042$ ($ =N$; $ _ loc = 1.018$), and $1.081$ ($ =0.5N$), and full data collapse of $ /N$ versus $u = (h_x - 1)N [-6, 4]$ to $4.23 10^-3$ ($T=0$), $2.88 10^-3$ ($ =N$), and $1.96 10^-3$ ($ =0.5N$).
 Dual formal and zero-float certification: Eighteen structural, Jordan--Wigner, and finite-matrix theorems are formally checked in standalone Mathlib-free Lean~4.36.0 (-DwarningAsError=true, 0 sorry, verbatim \#print axioms ledger and honest scope in Table~), paired with an AST-audited pure-stdlib zero-float verifier (ZERO\_FLOAT\_AST\_CLEAN, Sylvester $LDL^ $ + Temple 12-digit enclosures, Davis--Kahan-propagated explicit $8 8$ 3-qubit CPTP Petz without midpoint collapse, and 24/24 red-team mutation tests).

## Model, Jordan--Wigner Reduction, Petz Recovery, and Tripartition Protocols

## Open TFIM Hamiltonian and Exact Majorana Representation

We consider the open-boundary transverse-field Ising chain on $N$ qubits with zero longitudinal field ($h_z = 0$):

 H(h_x) \;=\; - _j=0^N-2 Z_j Z_j+1 \;-\; h_x _j=0^N-1 X_j, h_x 0,
 

where $X_j, Y_j, Z_j$ are Pauli operators on site $j \0, , N-1\$. The Hamiltonian commutes identically with the global $ Z_2$ spin-flip parity operator $P = _j=0^N-1 X_j$ ($[H(h_x), P] = 0$, $P^2 = I$). Introducing the $2N$ Hermitian Majorana fermion operators $a_j = ( _k<j X_k ) Z_j$ and $b_j = ( _k<j X_k ) Y_j$ satisfying $\a_j, a_k\ = \b_j, b_k\ = 2 _jk$ and $\a_j, b_k\ = 0$, one has $X_j = i a_j b_j$ and $Z_j Z_j+1 = -i a_j+1 b_j$, reducing~ to the exact free-fermion bilinear~:

 H(h_x) \;=\; i _j=0^N-1 _k=0^N-1 T_jk(h_x)\, a_j b_k, 
 T_jk(h_x) \;=\; -h_x\, _j,k \;+\; _j,k+1.
 

Let $T(h_x) = U diag( _0, , _N-1) V^ $ be the singular value decomposition (SVD) of $T(h_x)$ ordered as $0 _0 _1 _N-1$. In the bogoliubon basis $ _m = 12 _j (U_jm a_j + i V_jm b_j)$, the Hamiltonian diagonalizes as $H = _m=0^N-1 _m (2 _m^ _m - 1)$, so every single-quasiparticle excitation carries energy $2 _m$. In particular, the lowest excitation gap between the even-parity ground state and the odd-parity first excited state is the exact $ Z_2$ tunneling splitting

 (N, h_x) \;=\; E_1 - E_0 \;=\; 2\, _0(N, h_x).
 

At criticality $h_x = 1$, the eigenvalues of $T(1)^ T(1)$ are $4 ^2\! (2m+1) 2(2N+1)$~, so the exact singular values of $T(1)$ are $ _m = 2 (2m+1) 2(2N+1)$ ($m = 0, , N-1$), giving $ (N, 1) = 2 _0 = 4 2(2N+1) / N$ (dynamical exponent $z = 1$, quasiparticle velocity $v = 2$; e.g., at $N=8$, $4 ( /34) = 0.369073437853$, matching Table~ to all 12 digits).

For the thermal Gibbs state $ _ = e^- H / (e^- H)$ (and its $T 0$ limit $ $ with $ ( _m) 1$ for all $m$ when $h_x > 0$), the $N N$ Majorana cross-covariance block $G_jk = i a_j b_k _ $ is given exactly by

 G( , h_x) \;=\; -\,U\, diag\! ( ( _0), , ( _N-1) )\,V^ .
 

Because the Jordan--Wigner string cancels inside any contiguous interval $X = [s_0, s_1) \0, , N-1\$, the reduced density matrix $ _X = _X^c( _ )$ is Gaussian in the restricted Majorana operators $\a_j, b_j\_j X$, and its von Neumann entropy (in natural logarithms, nats) is determined exactly by the singular values $\ _ \_ =1^|X| [0, 1]$ of the principal submatrix $G_XX = G[s_0:s_1, s_0:s_1]$~:

 S( _X) \;=\; - _ =1^|X| ( 1+ _ 2 1+ _ 2 + 1- _ 2 1- _ 2 ).
 

For three contiguous adjacent intervals $A = [s_0, s_1)$, $B = [s_1, s_2)$ (collar width $w = |B|$), and $C = [s_2, s_3)$, all four blocks $AB$, $BC$, $B$, and $ABC$ are contiguous (Theorem~), so the exact conditional mutual information

 I(A:C B) \;=\; S( _AB) + S( _BC) - S( _B) - S( _ABC)
 

can be evaluated in $O(N^3)$ time for arbitrary $N$ and $ $, with zero truncation error.

## Petz Recovery Infidelity, JRSWW Envelope, and Tripartition Protocols

For any full-rank Gibbs state $ _ABC$ (or on the support of $ _B$ at $T=0$), the standard Petz recovery channel $ R_B BC$ reconstructing $ABC$ from $ _AB$ is the completely positive trace-preserving (CPTP) map~

 R_B BC( _AB) \;=\; _BC^1/2 ( _B^-1/2 _AB _B^-1/2 I_C ) _BC^1/2,
 

whose operational recovery error is quantified throughout this work (matching v1 and both verification engines) by the squared-fidelity infidelity:

 (w) \;=\; 1 - F\! ( _ABC,\, _ABC ), 
 F( , ) \;=\; ( \, \, )^2, 
 _ABC = R_B BC( _AB).
 

The universal recovery theorem of Junge et al.~ guarantees a rotated Petz map $ R_ rot$ obeying $- F( _ABC, R_ rot( _AB)) I(A:C B)$, which is equivalent to the infidelity upper bound

 1 - F\! ( _ABC,\, R_ rot( _AB) ) \; \; 1 - e^-I(A:C B) \; \; I(A:C B).
 

In our Spin-ED benchmarks ($N 10$), we evaluate the unrotated Petz channel~ directly and verify at all 10 checkpoints that $ (w) 1 - e^-I(A:C B) I(A:C B)$ holds with $ (w) / I(A:C B) [0.1855, 0.3249]$ (Section~).

Given a decay curve $E(w)$ (either direct Petz infidelity $ (w)$ for $N 10$, yielding $ ( )$, or exact CMI $I(w) = I(A:C B)$ for $N 256$, yielding $ ( )$) on integer collar widths $w \1, , w_ \$ and a target threshold $ > 0$, the effective recovery distance $ ( )$ is defined by log-linear interpolation at the first downward crossing $E(w_0) > E(w_0 + 1)$:

 ( ) \;=\; w_0 \;+\; E(w_0) - E(w_0) - E(w_0 + 1),
 

with right-censoring at $ ( ) = w_ $ only if $E(w) $ for all $w \1, , w_ \$, and left-censoring at $w_ = 1$ if $E(1) $. Whenever $ (w) I(w)$ holds for all $w$,~ immediately implies $ ( ) ( )$. We compare three tripartition protocols:

 Protocol~I (v1 Remainder, $d_ rem$): $A = [0, 2)$, $B = [2, 2+w)$, $C = [2+w, N)$ ($|A|=2$, $|C|=N-2-w$, $w_ = N - 3$).
 Protocol~II (Fixed-Block, $d_ f2$): $A = [0, 2)$, $B = [2, 2+w)$, $C = [2+w, 4+w)$ ($|A| = |C| = 2$, $w_ = N - 4$).
 Protocol~III (Conformal Proportional, $d_ conf$): $N = 16m$, $|A| = |C| = m = N/16$, $A = [0, m)$, $B = [m, m+w)$, $C = [m+w, 2m+w)$ ($w_ = 14m = 7N/8 = 0.875 N$).

## Analytical Theorems and Machine-Checked Lean~4.36.0 Formalization

We now prove the three governing structural theorems and state explicitly which matrix/algebraic identities (T1--T3, T8--T12, T16--T18) and elementary discrete/order sanity lemmas (T4--T7, T13--T15) are machine-checked in standalone Mathlib-free Lean~4.36.0 (lean/TfimPetzFssV2.lean, 18 public theorems, -DwarningAsError=true, 0 sorry) versus proven analytically in continuum/CFT form.

Let $A = [s_0, s_1)$, $B = [s_1, s_2)$, $C = [s_2, s_3)$ be three adjacent intervals in $\0, ,N-1\$ with lengths $a, w, c$ satisfying $s_0 + a + w + c N$.

 All four CMI blocks $AB, BC, B, ABC$ are contiguous intervals obeying $|AB| + |BC| = |B| + |ABC|$, ensuring exact cancellation of Jordan--Wigner strings in~--.
 In Protocol~I ($|C| = N - a - w$ with $a + w + 1 N$), $|C|$ varies simultaneously along both sweep axes: increasing $w w+1$ shrinks $|C|$ by $1$, whereas increasing $N N+1$ at fixed $w$ grows $|C|$ by $1$. At fixed global state $ $ (along $w w+1$ at fixed $N$, and across $N N+1$ once the local state has converged for $N $), strong subadditivity implies that expanding $C$ monotonically increases $I(A:C B)$, confounding finite-size scaling with target-block growth.
 Under any proportional family $|A| = |C| = N$ ($0 < < 1/2$), the aspect ratios $|A|/N = |C|/N = $ and maximum collar fraction $w_ /N = 1 - 2 $ are strictly $N$-invariant (for Protocol~III, $ = 1/16 w_ = 7N/8$).

Parts~(a) and~(c) follow immediately from interval endpoints $s_1 = s_0 + a$, $s_2 = s_1 + w$, $s_3 = s_2 + c$ and are machine-checked in Lean~4.36.0 as T1--T3 (with T3 matching Protocol~III directly at $N = 16m, = 1/16, w_ = 7N/8$). For~(b), the algebraic identities $(N - a - (w+1)) + 1 = N - a - w$ and $(N+1) - a - w = (N - a - w) + 1$ (T2) combine with data processing of CMI at fixed global state under discarding the final qubit of $C$: $I(A:C_1 C_2 B) - I(A:C_1 B) = I(A:C_2 B C_1) 0$. (At small $N $ where $H_N H_N+1$ shifts the global thermal state itself, the two effects compete; e.g., at $h_x = 0.80, = 12$, doublet decoherence lowers $I$ between $N=8$ and $N=10$.)

Consider the open TFIM Jordan--Wigner matrix $T(h_x) R^N N$ of~.

 Frobenius trace and exact $h_x = 0$ zero mode: For all $N 1$ and $h_x R$, $ (T^ T) = _i,j=0^N-1 T_ij^2 = N h_x^2 + (N - 1)$, specializing to $2N - 1$ at $h_x = 1$. At $h_x = 0$, column $N-1$ and row $0$ of $T(0)$ vanish identically, so $ _0(N, 0) = 0$ and $ (N, 0) = 0$.
 Exact interior telescoping and exponential tunneling upper bound: For every $0 < h_x < 1$, define the unnormalized edge-localized trial vector $v R^N$ by $v_k = h_x^k$ ($k = 0, , N-1$). Then $(T^ v)_k = v_k+1 - h_x v_k = 0$ identically for every interior site $0 k N-2$, leaving only the boundary component $(T^ v)_N-1 = -h_x^N$. Consequently, the Rayleigh quotient of $T T^ $ yields the exact finite-$N$ tunneling bound
 

 (N, h_x)^2 \;=\; 4\, _0(N, h_x)^2 \; \; 4\, \|T^ v\|_2^2\|v\|_2^2 \;=\; 4\,h_x^2N(1 - h_x^2)1 - h_x^2N.
 
 

 Two-level thermal $ Z_2$ doublet mixing: In the two-level ferromagnetic ground doublet $\|+ , |- \$ of opposite parity $P| = | $ separated by $ (N, h_x)$, the conditional odd-parity thermal weight $p_-(N) = (1 + e^ (N,h_x) )^-1$ is strictly increasing as $ (N, h_x)$ decreases with $N$, crossing $p_- = (1 + e)^-1 0.2689$ at $ = 1$ and approaching the incoherent parity mixture $p_- 1/2$ when $ 1$.

Part~(a): each column $j < N-1$ of $T$ has two nonzero entries $(-h_x, 1)$ contributing $h_x^2 + 1$, while column $N-1$ has only $-h_x$ contributing $h_x^2$, summing to $N h_x^2 + (N-1)$ (proven directly from jwEntry by induction in Lean T9, T11, T12). Part~(b): $(T^ v)_k = _i T_ik v_i = -h_x v_k + v_k+1 = -h_x^k+1 + h_x^k+1 = 0$ for $k < N-1$ (cleared of denominators as $q v_k+1 - p v_k = 0$ in Lean T10 for all rational $h_x = p/q$), while $(T^ v)_N-1 = -h_x v_N-1 = -h_x^N$. Since $\|v\|_2^2 = _k=0^N-1 h_x^2k = (1 - h_x^2N)/(1 - h_x^2)$ and $ _0^2 = _ (T T^ ) \|T^ v\|_2^2 / \|v\|_2^2$, multiplying by $4$ gives~. Part~(c): $x (1 + e^x)^-1$ is strictly decreasing on $[0, )$ (cross-multiplied integer ordering check in Lean T13). Because $h_x = 0.80 < 1$,~ forces $ (N, 0.80) 2 0.8^N 0.36/(1 - 0.8^2N)$, driving $ $ through $1$ at $N 9.9$ for $ = 12$. In the full $2^N$-dimensional Gibbs state, excited bulk modes ($m 1$) shift the total odd-parity probability $ 12(1 - _m ( _m))$ relative to the two-level $p_-$ by only $ 5 10^-6$ at $N=8, h_x=0.80, =12$ ($0.173311$ vs.\ $0.173306$).

 

 Fixed-$ $ thermal saturation no-go: At any fixed $ < $ in the 1D TFIM, the Majorana covariance $G( , h_x)$ decays exponentially with correlation length $ _G( , h_x)$ ($ _G( , 1) = v / = 2 / $ in the critical continuum CFT limit with velocity $v = 2$~). Because $I(A:C B)$ enters at quadratic order in the off-diagonal covariance block $G_AC$, it obeys a uniform exponential envelope $I(A:C B) C_ e^-w/ $ with thermal CMI correlation length $ ( , 1) = _G/2 = / $. Hence $ ( ; N) D_ ( , ) := (C_ / )$ uniformly in $N$, which forbids asymptotic power-law growth $N^ $ for every $ > 0$, drives $ _ loc(N) = ( (N_2)/ (N_1)) (N_2/N_1) 0$, and by~ also bounds $ ( ; N) D_ ( , )$.
 Fixed-block $T = 0$ algebraic saturation: At $T = 0$, $h_x = 1$, for fixed block sizes $|A| = |C| = a$ independent of $N$, critical CFT mutual information decays algebraically as $I(w) C_0(a)\, w^- _I$ ($ _I > 0$) for $a w N$. Solving $I(w) = $ yields the $N$-independent crossing width $d_ ( ) = (C_0(a)/ )^1/ _I$, so fixed-block $ ( ; N)$ saturates even at $T = 0$.
 Universal threshold-independent conformal CMI scaling ($ = 1, = 1$): Under conformal proportional blocks $|A| = |C| = N$ and either $T=0$ or quantum-critical thermal scaling $ = _ N$ ($z = 1$), 1+1D open-boundary Ising CFT covariance implies the finite-size scaling form
 

 I_N(w; h_x) \;=\; \! ( wN,\, u;\, , _ ) + O(N^-1), u \;=\; (h_x - 1) N^1/ , = 1.
 
 

 For any fixed threshold $ $ strictly inside the monotone bulk-crossing range of $ ( , u)$, inverting $ (x, u) = $ yields $ ( ; N) = x_ (u)\,N + O(1)$, establishing the universal threshold-independent exponent $ = 1$ and pseudocritical peak shift $|1 - h_x^*(N)| = |u^*( , , _ )|\, N^-1/ $ with $ = 1$, together with data collapse of $ ( ; N)/N$ versus $u = (h_x - 1)N$.

Parts~(a)--(c) follow directly from inverting the uniform exponential bound $I(w) C_ e^-w/ $, the fixed-block power law $I(w) C_0 w^- _I$, and the conformal scaling ansatz~ at constant $ $. Specifically, if an exact scale-invariant lattice profile satisfies $I(kN, kw) = I(N, w)$ for integer $k 1$, any bracketing pair $I(N, w_0) I(N, w_1)$ lifts to $(kw_0, kw_1)$ at size $kN$ (Lean T6), trapping the discrete crossing width inside $[kw_0, kw_1]$ and hence yielding $ ( ; kN) = k\, ( ; N) + O(k)$ (asymptotically $ = 1$). Table~ records the exact scope of all 18 Lean~4.36.0 declarations: substantive geometry, coarse-grid bias ($>14\%$ at $|1 - h_x^*| 0.035$), Jordan--Wigner telescoping/Frobenius, and finite matrix/spin certificates (T1--T3, T8--T12, T16--T18) alongside elementary discrete/order arithmetic checks (T4--T7, T13--T15, where T4 formally excludes linear/superlinear growth $ 1$ for bounded sequences while $0 < < 1$ is excluded analytically in~(a)). The continuum CFT asymptotics~ are corroborated across four octaves ($N = 16 256$) in Section~.

 
 Exact scope and verbatim \#print axioms ledger for all 18 public theorems in lean/TfimPetzFssV2.lean (Lean~4.36.0, Mathlib-free, -DwarningAsError=true, 0 sorryAx). Group~I (T1--T3, T8--T12, T16--T18): substantive structural, Jordan--Wigner, and finite matrix/spin certificates. Group~II (T4--T7, T13--T15): elementary discrete/order arithmetic sanity lemmas.

 
 2.2pt
 !%

@llll@
 
ID & Lean Declaration & Verbatim Axioms & Formal Scope \\
 
T1 & contiguous\_four\_blocks\_valid & [propext, Classical.choice, Quot.sound] & $ s_0,a,w,c,N$ (contiguity) \\
T2 & v1\_remainder\_c\_confound & [propext, Classical.choice, Quot.sound] & $ N,a,w$ ($|C|$ confound) \\
T3 & conformal\_proportional\_blocks\_exact & [propext, Classical.choice, Quot.sound] & $ m N$ ($ =1/16, w_ =7N/8$) \\
T4 & thermal\_saturation\_no\_linear\_growth & [propext, Quot.sound] & bdd.\ $ d_ eff<CN$ ($ 1$ check) \\
T5 & fixed\_block\_algebraic\_threshold\_N\_independent & none (kernel-pure) & $w w' C w'^ $ (order) \\
T6 & conformal\_scale\_invariance\_kappa\_one & none (kernel-pure) & bracket lift $(w_0,w_1) (kw_0,kw_1)$ \\
T7 & log\_linear\_interp\_monotone\_and\_bounded & [propext, Classical.choice, Quot.sound] & interp.\ numerator bounds ($ Z$) \\
T8 & coarse\_grid\_relative\_error\_exceeds\_14pct & [propext, Quot.sound] & $ =10,| h_x| 35$ ($>14\%$) \\
T9 & jw\_exact\_zero\_mode\_at\_h0 & [propext, Quot.sound] & $ N N$ ($T(0)$ zero mode) \\
T10 & jw\_edge\_mode\_exact\_telescoping & [propext, Quot.sound] & $ p,q,N,k$ ($h_x=p/q$ exact) \\
T11 & jw\_frobenius\_trace\_identity & [propext, Classical.choice, Quot.sound] & $ N 1,h_x$ (direct on jwEntry) \\
T12 & jw\_critical\_frobenius\_trace & [propext, Classical.choice, Quot.sound] & $ N 1$ ($h_x=1$: $2N-1$) \\
T13 & doublet\_thermal\_mixing\_monotone & [propext, Quot.sound] & cross-mult.\ order ($E_1 E_2 S$) \\
T14 & ising\_nu\_one\_peak\_shift\_halving & [propext, Quot.sound] & $N s_N=2N s_2N s_N=2s_2N$ \\
T15 & jrsww\_cmi\_envelope\_order & [propext, Classical.choice, Quot.sound] & $0 E B I$ (order check) \\
T16 & cert\_jw\_T4\_symmetric\_trace\_and\_zero\_mode & none (kernel-pure) & $N=4,h_x \0,1,2\$ (decide) \\
T17 & cert\_jw\_T6\_edge\_telescoping\_hx\_080 & [propext, Quot.sound] & $N=6,h_x=4/5$ (decide) \\
T18 & cert\_spin3\_z2\_parity\_symmetry & [propext] & $N=3$ ($ 8$, decide) \\
 

## Pure-Stdlib Zero-Float Rational and Interval Certification

To verify the $ Z_2$ doublet crossover and exact Spin-Space Petz recovery independently of IEEE-754 floating-point libraries, we built a pure-stdlib Python verifier (scripts/ verify\_tfim\_petz\_fss\_v2.py) that self-audits its own Abstract Syntax Tree (AST) before execution and passes ZERO\_FLOAT\_AST\_CLEAN (0 float/complex literals, 0 float() calls, 0 banned imports such as numpy, scipy, or math; using only fractions.Fraction and arbitrary-precision integers). The verifier executes four deterministic suites sealed by MASTER\_SHA256 $=$ b757c97d81437fc11d4713d7d9ff4f357f47faa43abe21ee821a14f1e863f024:

 Suite~A (Exact Rational JW Identities \& Spin Parity): Verifies symmetry, $ (T^ T) = N h_x^2 + (N-1)$, exact interior telescoping $(T^ v)_k = 0$, and the closed-form Rayleigh bound~ in exact rational arithmetic for $N \4, 6, 8, 10, 12\$ at $h_x = 4/5$ and $N = 8$ at $h_x = 1$, plus exact spin-basis commutation $[H, P] = 0$ for $N = 3$ ($ 8$) and $N = 4$ ($ 16$).
 Suite~B (Sylvester $LDL^ $ + Temple 12-Digit $ $ \& Thermal Mixing Enclosures): For $M = T^ T Q^N N$, exact rational $LDL^ $ factorization certifies Sylvester inertia $[1, 0, N-1]$ of $M - _ sep I$ (proving $ _0 < _ sep < _1$), and exact rational residual vectors with $\|M u - u\|_2^2 / \|u\|_2^2 < 10^-34$ yield Temple lower and Rayleigh upper enclosures certifying $ = 2 _0$ to 12 exact decimal digits~. An 88-bit rational Taylor--Lagrange enclosure for $ ( )$ then certifies both $ $ and the two-level doublet weight $p_- = (1 + e^ )^-1$ rigorously (Table~). This proves without a single floating-point operation that at $h_x = 4/5, = 12$, $ $ crosses unity strictly between $N = 9$ ($1.2225199677 > 1$) and $N = 10$ ($0.9627631402 < 1$).
 Suite~C (Davis--Kahan-Propagated Full $8 8$ 3-Qubit CPTP Petz Recovery): Constructs the $8 8$ exact rational spin Hamiltonian $H(h_x)$ for $N = 3$ ($h_x \4/5, 1\$), certifies the non-degenerate ground state $E_0$ via Sylvester inertia $[1, 0, 7]$ and Temple enclosures, computes the rigorous Davis--Kahan Euclidean perturbation radius $ _ DK = 2\,\|Hv - v\|_2 / (\|v\|_2( _ sep - )) < 10^-15$, and inflates every component of the normalized ground-state interval vector $| _0 $ by $ _ DK$. Propagating full 88-bit outward-rounded intervals without midpoint collapse, Suite~C constructs the explicit $4 4$ matrix square root $ _BC^1/2 = V _A^-1/2 V^ $ (verifying entrywise on all 16 entries that $( _BC^1/2)^2 - _BC 0$), builds the explicit $8 8$ output state $ _ABC$ of~ for $A=\0\, B=\1\, C=\2\$, and certifies directly on the $8 8$ matrix that $ ( _ABC) = 1.000000000000 1$ and $ = 1 - _0| _ABC| _0 = 0.128231744078$ ($h_x = 4/5$) and $0.081917947060$ ($h_x = 1$) to 12 exact decimal digits.
 Suite~D (24/24 Genuine Red-Team Mutations): Injects 24 independent adversarial mutations covering JW matrix perturbations (M01--M04), parity-breaking $h_z$ terms (M05--M06), mis-placed Sylvester spectral separators (M07--M12), perturbed eigenvectors (M13--M15), Petz trace violations (M16--M18), domain/interval guards (M19--M23), and Rayleigh ordering inversions (M24); all 24/24 are caught cleanly.

 
 Zero-float certified $ Z_2$ tunneling gap $ $, thermal ratio $ $ ($ =12$), two-level doublet odd-parity weight $p_-$, Sylvester inertia $[n_-, n_0, n_+]$ (Suite~B), and Davis--Kahan-propagated explicit $8 8$ 3-qubit CPTP Petz infidelity $ = 1 - F$ (Suite~C). Every reported digit is rigorously enclosed in exact rational/interval arithmetic.

 
 4.8pt

@cccccccl@
 
Suite & $N$ & $h_x$ & $ $ (12 digits) & $ $ ($ =12$) & $p_-$ & Sylvester & Certified Observable \\
 
B & 8 & $4/5$ & $0.130198030518$ & $1.5623763662$ & $0.1733059183$ & $[1,0,7]$ & $ > 1$ (cat coherent) \\
B & 9 & $4/5$ & $0.101876663971$ & $1.2225199677$ & $0.2274932871$ & $[1,0,8]$ & $ > 1$ (last coherent $N$) \\
B & 10 & $4/5$ & $0.080230261683$ & $0.9627631402$ & $0.2763253094$ & $[1,0,9]$ & $ < 1$ (crossover!) \\
B & 11 & $4/5$ & $0.063473419124$ & $0.7616810295$ & $0.3182814078$ & $[1,0,10]$ & $ < 1$ (thermal mixing) \\
B & 12 & $4/5$ & $0.050380898024$ & $0.6045707763$ & $0.3532986697$ & $[1,0,11]$ & $ < 1$ (strong mixing) \\
 
B & 8 & $1$ & $0.369073437853$ & $4.4288812542$ & $0.0117872304$ & $[1,0,7]$ & Critical gap $4 ( /34)$ \\
B & 10 & $1$ & $0.298920374346$ & $3.5870444921$ & $0.0269344715$ & $[1,0,9]$ & Critical gap $4 ( /42)$ \\
B & 12 & $1$ & $0.251162078117$ & $3.0139449374$ & $0.0467998485$ & $[1,0,11]$ & Critical gap $4 ( /50)$ \\
 
C & 3 & $4/5$ & 2c$E_0 = -3.009022119781$ & $ ( _8 8)=1$ & $[1,0,7]$ & $ = 0.128231744078$ \\
C & 3 & $1$ & 2c$E_0 = -3.493959207435$ & $ ( _8 8)=1$ & $[1,0,7]$ & $ = 0.081917947060$ \\
 

## Numerical Benchmarks over Five Octaves ( $N = 8 256$
N = 8 to 256)

All numerical benchmarks were executed in deterministic single-threaded IEEE-754 double precision via scripts/tfim\_petz\_fss\_v2.py (total wall time $303.9 s$ on OVH Limburgo), writing BOM-free JSON records validated by our automated pytest suite.

## Machine-Precision Spin-ED vs.\ Majorana-JW Cross-Check

Before deploying the $O(N^3)$ Majorana engine up to $N = 256$, we cross-checked it against full $2^N 2^N$ Spin-ED Gibbs states ($N = 8, 10$, $ = 12$, $|A| = |C| = 2$, $w = N - 4$) across five transverse fields spanning the ferromagnetic, critical, and paramagnetic phases (Table~). Across all 10 checkpoints, Spin-ED and Majorana-JW agree to machine precision: $ | I| = 2.15 10^-14$ and $ | | = 5.27 10^-15$. Direct evaluation of the CPTP Petz infidelity $ = 1 - F$ confirms $| ( _ABC) - 1| 3.34 10^-15$ and strict satisfaction of the JRSWW bound $ 1 - e^-I I$ ($10/10$) with ratio $ / I(A:C B) [0.1855, 0.3249]$ (Fig.~(b)).

 
 Exact machine-precision cross-check between full $2^N$-dimensional Spin-ED Gibbs states and the $O(N^3)$ Jordan--Wigner Majorana engine ($ = 12$, fixed blocks $|A|=|C|=2$, $w = N-4$, $ = 1 - F$).

 
 5.0pt

@ccccccccc@
 
$N$ & $h_x$ & $ $ (ED) & $| |$ & $I_ ED$ & $| I|$ & $ $ (Petz) & $ / I$ & JRSWW \\
 
8 & 0.80 & 0.13019803 & $2.8 10^-17$ & 0.06196408 & $5.4 10^-15$ & 0.01149431 & 0.1855 & PASS \\
8 & 0.95 & 0.29927503 & $5.3 10^-15$ & 0.08619869 & $1.9 10^-14$ & 0.01916964 & 0.2224 & PASS \\
8 & 1.00 & 0.36907344 & $1.7 10^-15$ & 0.08197499 & $8.7 10^-15$ & 0.01993454 & 0.2432 & PASS \\
8 & 1.05 & 0.44381751 & $3.3 10^-15$ & 0.07436069 & $3.1 10^-15$ & 0.01973536 & 0.2654 & PASS \\
8 & 1.20 & 0.68931508 & $3.6 10^-15$ & 0.04850053 & $2.1 10^-14$ & 0.01575905 & 0.3249 & PASS \\
 
10 & 0.80 & 0.08023026 & $3.1 10^-16$ & 0.04640405 & $5.7 10^-15$ & 0.00874814 & 0.1885 & PASS \\
10 & 0.95 & 0.23141398 & $8.9 10^-16$ & 0.07251053 & $2.8 10^-15$ & 0.01416351 & 0.1953 & PASS \\
10 & 1.00 & 0.29892037 & $3.2 10^-15$ & 0.07259725 & $8.2 10^-15$ & 0.01566648 & 0.2158 & PASS \\
10 & 1.05 & 0.37261872 & $4.9 10^-15$ & 0.06841515 & $5.6 10^-15$ & 0.01637931 & 0.2394 & PASS \\
10 & 1.20 & 0.61900708 & $2.2 10^-15$ & 0.04713960 & $4.8 10^-15$ & 0.01436535 & 0.3047 & PASS \\
 

## Forensic Audit of Version~1 and the Z2 Doublet Mechanism

Figure~(a) displays our direct Spin-ED CPTP Petz sweeps for Protocol~I ($|A|=2$, $|C|=N-2-w$, $ = 12$) at $N = 8, 9$. At $N = 9$, exact Spin-ED yields $ (h_x^*=0.94; 3 10^-3) = 5.7266$ (v1 Table~1: $5.7280$), baseline $ (h_x=0.80; 3 10^-3) = 5.3050$ (v1: $5.31$), $ (h_x^*=0.94; 5 10^-3) = 5.1967$, and baseline $ (h_x=0.80; 5 10^-3) = 4.6552$ (v1: $4.66$). Direct Protocol~I Spin-ED CPTP Petz evaluation at $N = 10, h_x = 0.80, = 12$ yields $ (5 10^-3) = 4.5406$ (and $ (3 10^-3) = 5.3860$), directly reproducing v1 Remark~3.1's off-critical drop $4.66 4.54$ to $6 10^-4$. At $N = 8$, the $ = 3 10^-3$ curve already hits the geometric collar ceiling $w_ = N - 3 = 5.0$ across the entire evaluated range $h_x [0.80, 1.10]$, illustrating how tightly v1's window was hemmed in by right-censoring.

Figure~(b) explains this $N=9 10$ drop mechanistically: as certified without floats in Table~, $ (N, 0.80)$ drops from $1.5624$ ($N=8$) and $1.2225$ ($N=9$) to $0.9628$ ($N=10$), $0.7617$ ($N=11$), $0.6046$ ($N=12$), and $0.3833$ ($N=14$). Consequently, the ground-doublet odd-parity population $p_-$ rises steadily from $0.1733$ to $0.4053$, eroding long-range ferromagnetic cat-state coherence precisely across $N = 9 10$. Simultaneously, on v1's coarse $h_x$-grid ($ h_x = 0.01$), rounding errors of $ 0.005$ introduce $>14\%$ relative distortion whenever $|1 - h_x^*| 0.035$ (Lean T8), precluding any reliable extraction of $ $ from v1's raw grid.

 
 [width= ]../figures/fig1_v1_forensic_doublet.pdf
 Forensic resolution of Version~1. (a)~Exact Spin-ED CPTP Petz sweeps at $N = 8, 9$ ($ = 12$, Protocol~I) reproduce v1 Table~1 ($N=9$, $ =3 10^-3$: $5.7266$ vs.\ $5.7280$) and reveal complete ceiling saturation ($w_ =5$) across $h_x [0.80, 1.10]$ at $N=8$; direct $N=10, h_x=0.80$ Spin-ED Petz confirms the $4.6552 4.5406$ drop at $ = 5 10^-3$. (b)~$ Z_2$ doublet thermal-mixing crossover at $h_x = 0.80, = 12$: $ (N)$ crosses $1$ strictly between $N=9$ and $N=10$ (hollow symbols: zero-float Sylvester/Temple certificates, Table~), raising $p_-$ from $0.1733$ to $0.4053$.

## Five-Octave Refutation of Fixed- $ $
beta Power-Law Scaling and Fixed-Block T=0 Saturation

Extending Protocol~I ($d_ rem^ CMI$) and Protocol~II ($d_ f2^ CMI$) at fixed $ = 12, h_x = 1.0$ across five octaves ($N = 12 256$) delivers a decisive refutation of asymptotic power-law scaling (Table~, Fig.~(a)). After initial ceiling-dominated growth between $N = 12$ and $N = 24$, both protocols plateau completely: $d_ rem^ CMI(3 10^-3)$ converges to $13.97053$ (with $ _ loc$ collapsing from $+1.0618$ at $12 16$ to $+0.3204$ at $16 24$, $+0.0146$ at $24 32$, $+0.0004$ at $32 48$, and $| _ loc(N)| < 3 10^-11$ at $ = 3 10^-3$ for all $N 128$, reaching the IEEE-754 floating-point roundoff floor; similarly $| _ loc| < 3 10^-10$ at $ = 10^-4$), while $d_ f2^ CMI(3 10^-3) 10.73081$ and $d_ f2^ CMI(10^-4) 23.47078$. Fitting the bulk exponential tail at $N = 256$ yields an asymptotic thermal CMI decay length $ = 3.7735$, closely matching the 1D critical Majorana CFT prediction $ = _G/2 = / = 12/ = 3.8197$ ($1.2\%$ lattice-dispersion correction). By the JRSWW bound $ $, direct Petz recovery length is likewise bounded uniformly in $N$ at fixed $ = 12$.

Crucially, simply setting $T = 0$ while retaining fixed block sizes ($|A| = |C| = 2$) still fails to produce divergent scaling. Figure~(b) compares the $N = 256, h_x = 1.0$ CMI profiles at $ = 12$ (exponential) versus $T = 0$ (power law): at $T = 0$, pre-asymptotic empirical fits over $w [6, 24]$ give $I(w) w^- _I$ with $ _ edge = 1.6007$ (open-boundary block $A=[0,2)$) and $ _ bulk = 1.7017$ (bulk-centered block; steepening toward $ 1.81$ on $w [32, 64]$). Accordingly, as $N$ grows from $48$ to $256$, fixed-block $T = 0$ CMI recovery distances saturate monotonically from above to finite $N$-independent limits: $d_ f2^ CMI, T=0(3 10^-3): 21.820 20.477 19.724 19.490 19.329 19.274$, and $d_ f2^ CMI, T=0(10^-3): 47.181\ (N=64) 38.625\ (N=96) 37.078\ (N=128) 36.146\ (N=192) 35.846\ (N=256)$, confirming Theorem~(b).

 
 Five-octave thermal saturation of the CMI recovery length $ $ at fixed $ = 12, h_x = 1.0$ ($N = 12 256$). Both v1 remainder ($d_ rem$) and fixed-block ($d_ f2$) protocols saturate to finite constants with $| _ loc(N)| < 3 10^-11$ for $N 128$ ($ = 3 10^-3$) and $ 3.7735 / = 3.8197$.

 
 5.2pt

@rccccccc@
 
$N$ & $d_ rem(3 10^-3)$ & $ _ loc(d_ rem)$ & $d_ f2(3 10^-3)$ & $ _ loc(d_ f2)$ & $d_ f2(10^-4)$ & $d_ rem(10^-4)$ & $ $ \\
 
12 & 9.00000 & --- & 8.00000 & --- & 8.00000 & 9.00000 & --- \\
16 & 12.21527 & $+1.0618$ & 12.00000 & $+1.4094$ & 12.00000 & 13.00000 & --- \\
24 & 13.90972 & $+0.3204$ & 10.74858 & $-0.2716$ & 20.00000 & 21.00000 & 4.3550 \\
32 & 13.96831 & $+0.0146$ & 10.73142 & $-0.0056$ & 23.67459 & 26.34023 & 4.0136 \\
48 & 13.97051 & $+0.0004$ & 10.73081 & $-0.0001$ & 23.47081 & 26.88578 & 3.7737 \\
64 & 13.97053 & $+5.4 10^-6$ & 10.73081 & $-1.9 10^-6$ & 23.47078 & 26.88585 & 3.7735 \\
96 & 13.97053 & $+5.9 10^-8$ & 10.73081 & $-2.1 10^-8$ & 23.47078 & 26.88585 & 3.7735 \\
128 & 13.97053 & $+1.6 10^-11$ & 10.73081 & $-5.8 10^-12$ & 23.47078 & 26.88585 & 3.7735 \\
192 & 13.97053 & $-1.8 10^-11$ & 10.73081 & $-9.2 10^-12$ & 23.47078 & 26.88585 & 3.7735 \\
256 & 13.97053 & $-4.1 10^-12$ & 10.73081 & $+2.5 10^-11$ & 23.47078 & 26.88585 & 3.7735 \\
 

 
 [width= ]../figures/fig2_thermal_saturation.pdf
 Refutation of asymptotic power-law scaling under fixed $ = 12$ and fixed-block $T = 0$ geometries. (a)~Over five octaves ($N = 12 256$) at $ = 12, h_x = 1.0$, $d_ rem^ CMI$ and $d_ f2^ CMI$ plateau completely while $| _ loc(N)| < 3 10^-11$ for $N 128$. (b)~Critical $N = 256$ fixed-block ($|A|=|C|=2$) CMI profiles show exponential thermal screening at $ = 12$ ($ = 3.774 / = 3.820$) and algebraic CFT decay at $T=0$ ($w^-1.601$ edge, $w^-1.702$ bulk on $w [6,24]$), both saturating $ ( ; N)$ to finite $N$-independent values.

## Uncensored Conformal Proportional-Block CMI FSS, $ 1$
kappa -> 1, nu -> 1, and Data Collapse

To observe true universal critical scaling of the CMI recovery length $ $, both geometric confounding and fixed-block saturation must be eliminated simultaneously via Protocol~III ($|A| = |C| = N/16$, $A=[0,m)$ at the open boundary---placing the tripartition in open boundary CFT with $O(1/N)$ finite-size corrections---and $w_ = 7N/8 = 0.875 N$). Table~ and Figures~-- present the complete four-octave CMI results across $N \16, 32, 48, 64, 96, 128, 192, 256\$ in three scaling regimes:

 Zero-temperature proportional-block scaling ($T = 0$): Note an important physical feature of Protocol~III at $T=0, h_x < 1$: for interior widths $w < w_ $, the complement $(ABC)^c$ is nonempty and tracing it out decoheres the ferromagnetic $ Z_2$ cat state, so $I(A:C B)$ decays exponentially in the bulk before rebounding only as $w w_ $ (when $ABC [0, N)$ approaches the pure full chain and $S( _ABC) 0$). Consequently, the exact first-crossing definition~---evaluated without assuming global monotonicity near $w_ $---is 100\% uncensored at both $h_x = 1$ and the ferromagnetic peak $h_x^*(N)$ across all $N [16, 256]$ (all\_peaks\_uncensored = True)! Over $N [32, 256]$, we obtain $ _ crit = 0.9789$ ($2 10^-2$), $0.9762$ ($10^-2$), and $0.9721$ ($6 10^-3$) ($R^2 > 0.99994$), $ _ peak(10^-2) = 0.9610$ ($d_ peak/N: 0.3712 0.3411$), and rescaled peak shift $N(1 - h_x^*(N))$ converging smoothly from $1.4253$ ($N=32$) to $1.3719$ ($N=256$), giving $ _ eff = 0.983$ (local $128 256$: $ _ loc = 0.992$, within $0.8\%$ of exact 1D Ising $ = 1$).
 Quantum-critical thermal scaling ($ = _ N$ with $ _ \1, 0.5\$): Scaling $ = _ N$ preserves conformal invariance at criticality ($z = 1$) while removing the pure-chain $w w_ $ boundary rebound completely ($S( _ABC) > 0$). Every critical crossing and every interior peak across $N = 16 256$ is 100\% uncensored (all\_peaks\_uncensored = True). For $ = N$ over $N [32, 256]$, we obtain threshold-independent $ _ crit = 0.9819$ ($10^-2$), $0.9836$ ($5 10^-3$), $0.9856$ ($3 10^-3$) ($R^2 > 0.99997$) and $ _ peak(3 10^-3) = 0.9895$; for $ = 0.5N$, $ _ crit = 0.9872, 0.9891, 0.9905$ ($R^2 > 0.99998$) and $ _ peak = 0.9925$ (Fig.~(a)).
 Sub-grid peak shift recovering 1D Ising $ = 1$: Locating the interior peak $h_x^*(N)$ to $10^-6$ precision via golden-section search removes v1's coarse-grid bias completely (Fig.~(b)). Fitting $|1 - h_x^*(N)| N^-1/ $ over $N [32, 256]$ gives $ _ eff = 0.983$ ($T=0$), $ _ eff = 1.042$ ($ = N$), and $ _ eff = 1.081$ ($ = 0.5N$). For $ = N$, $N(1 - h_x^*(N))$ converges monotonically to an $O(1)$ constant ($0.7037 0.7406 0.7597 0.7660 0.7690$, giving local $128 256$ slope $ _ loc = 1.018$, within $1.8\%$ of $ = 1$).
 Full FSS data collapse: Plotting $ ( ; N)/N$ against the single scaling variable $u = (h_x - 1)N$ for $N \32, 64, 128, 256\$ collapses all system sizes onto universal master curves (Fig.~(a)). Across the scaling window $u [-6, 4]$ (zero censored points in all three regimes), the maximum pointwise discrepancy between $N = 128$ and $N = 256$ is $4.23 10^-3$ ($T = 0, = 10^-2$), $2.88 10^-3$ ($ = N, = 3 10^-3$), and $1.96 10^-3$ ($ = 0.5N, = 3 10^-3$; extending to $u [-8, 4]$ keeps the $ =0.5N$ discrepancy below $2.63 10^-3$).

 
 Conformal proportional-block CMI FSS ($|A| = |C| = N/16$, $w_ = 7N/8$) across four octaves ($N = 16 256$). Every critical crossing and interior peak across $T=0$, $ = N$, and $ = 0.5N$ is 100\% uncensored. Fit exponents are evaluated over the three-octave asymptotic range $N [32, 256]$.

 
 2.4pt
 !%

@rccccccccc@
 
& & 2c$T=0$ ($ = 10^-2$) & 3cQuantum-Critical $ = N$ ($ = 3 10^-3$) & 3cQuantum-Critical $ = 0.5N$ ($ = 3 10^-3$) \\
 (lr)3-4 (lr)5-7 (lr)8-10
$N$ & $N (1)$ & $d_ crit/N$ & $N(1-h_x^*)$ & $d_ crit/N$ & $d_ peak/N$ & $N(1-h_x^*)$ & $d_ crit/N$ & $d_ peak/N$ & $N(1-h_x^*)$ \\
 
16 & 3.0452 & 0.32941 & 1.5099 & 0.56061 & 0.58544 & 0.6368 & 0.39731 & 0.40025 & 0.4819 \\
32 & 3.0930 & 0.31449 & 1.4253 & 0.54951 & 0.57828 & 0.7037 & 0.39193 & 0.39666 & 0.6279 \\
48 & 3.1091 & 0.30891 & 1.4056 & 0.54409 & 0.57459 & 0.7280 & 0.38928 & 0.39460 & 0.6725 \\
64 & 3.1172 & 0.30593 & 1.3950 & 0.54104 & 0.57233 & 0.7406 & 0.38779 & 0.39343 & 0.6933 \\
96 & 3.1253 & 0.30276 & 1.3845 & 0.53762 & 0.56968 & 0.7533 & 0.38620 & 0.39213 & 0.7139 \\
128 & 3.1293 & 0.30120 & 1.3792 & 0.53579 & 0.56818 & 0.7597 & 0.38537 & 0.39145 & 0.7245 \\
192 & 3.1334 & 0.29959 & 1.3743 & 0.53388 & 0.56655 & 0.7660 & 0.38451 & 0.39075 & 0.7357 \\
256 & 3.1355 & 0.29878 & 1.3719 & 0.53291 & 0.56569 & 0.7690 & 0.38407 & 0.39039 & 0.7416 \\
 
 2@lFit ($N [32,256]$) & $ =0.9762$ & $ _ eff=0.983$ & $ =0.9856$ & $ =0.9895$ & $ _ eff=1.042$ & $ =0.9905$ & $ =0.9925$ & $ _ eff=1.081$ \\
 2@lExact CFT / Ising & $ = 1$ & $ = 1$ & $ = 1$ & $ = 1$ & $ = 1$ & $ = 1$ & $ = 1$ & $ = 1$ \\
 

 
 [width= ]../figures/fig3_conformal_fss_nu.pdf
 Conformal proportional-block CMI FSS ($|A| = |C| = N/16$, 100\% uncensored across $N = 16 256$). (a)~Normalized CMI recovery lengths $ ( ; N)/N$ approach finite constants across thresholds and scaling protocols, recovering the universal threshold-independent exponent $ 1$. (b)~Sub-grid pseudocritical shift $|1 - h_x^*(N)|$ follows exact 1D Ising $1/N$ scaling across all three protocols ($ _ eff = 0.983$ at $T=0$, $1.042$ at $ =N$, $1.081$ at $ =0.5N$); inset shows $N(1 - h_x^*)$ converging to $O(1)$ constants.

 
 [width= ]../figures/fig4_collapse_and_crosscheck.pdf
 (a)~Full FSS data collapse of the scaled CMI recovery length $ (3 10^-3; N)/N$ versus $u = (h_x - 1)N$ for $N \32, 64, 128, 256\$ in the quantum-critical $ = N$ and $ = 0.5N$ protocols ($ | _128,256| = 2.88 10^-3$ and $1.96 10^-3$ on $u [-6,4]$). (b)~Exact Spin-ED vs.\ Majorana-JW cross-check ($| I| 2.15 10^-14$) and direct CPTP Petz-to-CMI ratios $ /I [0.1855, 0.3249] < 1$ ($10/10$ JRSWW pass).

## Scope, Limitations, and Open Directions

To maintain strict transparency between proven theorems, finite-size numerical audits, and future extensions, we highlight three explicit scope boundaries:

 Direct CPTP Petz ($N 10$) vs.\ JRSWW CMI upper envelope ($N [12, 256]$): Exact Hilbert-space evaluation of the Petz map~ scales as $O(8^N)$ in dense arithmetic and is therefore executed directly up to $N = 10$ (Spin-ED, Table~ and Section~) and $N = 3$ (Davis--Kahan-propagated explicit $8 8$ zero-float, Table~). For $N = 12 256$, our five-octave FSS tracks the exact CMI recovery length $ ( ; N)$. By JRSWW~, $ ( ; N) ( ; N)$, so the fixed-$ $ and fixed-block $T=0$ saturation results rigorously bound $ $ from above; conversely, at criticality, the $ 1, 1$ scaling is established for the CMI upper envelope $ $, while direct large-$N$ evaluation of the unrotated Gaussian Petz fidelity in Majorana covariance space (given that $ /I$ shifts modestly from $0.2432$ at $N=8$ to $0.2158$ at $N=10$ at $h_x=1$) remains a concrete open benchmark.
 Formal vs.\ analytical division: As documented in Table~, our standalone Lean~4.36.0 development checks the substantive geometry (T1--T3, matching $ =1/16$), coarse-grid bias (T8), Jordan--Wigner zero mode, edge telescoping, and universal jwEntry Frobenius trace (T9--T12), and finite matrix/spin certificates (T16--T18), alongside elementary discrete/order sanity lemmas (T4--T7, T13--T15), without Mathlib or sorry. The continuum 1+1D CFT asymptotics ($ _G = 2 / $, $ = / $, and~) remain analytical proofs corroborated over four octaves.
 Non-integrable perturbations ($h_z 0$): Adding a longitudinal field $h_z _j Z_j$ breaks $ Z_2$ symmetry and Jordan--Wigner integrability, transitioning the model into the massive $E_8$ / interacting regime. Extending proportional-block recovery scaling to $h_z 0$ via matrix product operators (MPO/DMRG) is a natural direction for future work.

## Conclusions and Reproducibility

Version~2 of ARR-2026-0MHWPSFFX696C8KW resolves all ambiguities of the original $N \9,10,11,12\$ study. We showed that v1's threshold-dependent apparent exponents $ ( )$ were pre-asymptotic artifacts of fixed $ = 12$ thermal saturation and $|C|$-confounded remainder geometry, while its off-critical $h_x = 0.80$ baseline drop ($4.6552 4.5406$ directly verified in Spin-ED CPTP Petz) arose from the $ Z_2$ doublet thermal-mixing crossover $ = 1$ occurring precisely between $N = 9$ and $N = 10$. Moving to conformal proportional tripartitions $|A| = |C| = N/16$ removes both censoring and geometric confounding, cleanly recovering universal threshold-independent linear CMI scaling ($ 1$), the exact 1D Ising correlation-length exponent ($ 1$ across $T=0$, $ =N$, and $ =0.5N$), and quantitative FSS data collapse across four octaves ($N 256$).

All Lean~4.36.0 sources, the AST-audited pure-stdlib zero-float verifier (MASTER\_SHA256 $=$ b757c97d81437fc11d4713d7d9ff4f357f47faa43abe21ee821a14f1e863f024), the five-octave Spin-ED + Majorana-JW benchmark script, BOM-free JSON datasets, plotting scripts, and automated pytest suite are publicly archived under the MIT license at https://github.com/lluiseriksson/tfim-petz-recovery-fss-v2.

99
 
 LiebSchultzMattis1961
E.~Lieb, T.~Schultz, and D.~Mattis,
``Two soluble models of an antiferromagnetic chain,''
Ann.\ Phys. 16, 407--466 (1961).

 Pfeuty1970
P.~Pfeuty,
``The one-dimensional Ising model with a transverse field,''
Ann.\ Phys. 57, 79--90 (1970).

 Petz1986
D.~Petz,
``Sufficient subalgebras and the relative entropy of states of a von Neumann algebra,''
Commun.\ Math.\ Phys. 105, 123--131 (1986).

 Petz1988
D.~Petz,
``Sufficiency of channels over von Neumann algebras,''
Q.\ J.\ Math. 39, 97--108 (1988).

 FawziRenner2015
O.~Fawzi and R.~Renner,
``Quantum conditional mutual information and approximate Markov chains,''
Commun.\ Math.\ Phys. 340, 575--611 (2015).

 JRSWW2018
M.~Junge, R.~Renner, D.~Sutter, M.~M.~Wilde, and A.~Winter,
``Universal recovery maps and approximate sufficiency of quantum relative entropy,''
Ann.\ Henri Poincar\'e 19, 2955--2978 (2018).

 Kitaev2001
A.~Yu.~Kitaev,
``Unpaired Majorana fermions in quantum wires,''
Phys.-Usp. 44, 131--136 (2001).

 Peschel2003
I.~Peschel,
``Calculation of reduced density matrices from correlation functions,''
J.\ Phys.\ A: Math.\ Gen. 36, L205--L208 (2003).

 CalabreseCardy2009
P.~Calabrese and J.~Cardy,
``Entanglement entropy and conformal field theory,''
J.\ Phys.\ A: Math.\ Theor. 42, 504005 (2009).

 Bhatia1997
R.~Bhatia,
Matrix Analysis, Graduate Texts in Mathematics Vol.~169 (Springer, New York, 1997).

 Kato1995
T.~Kato,
Perturbation Theory for Linear Operators, 2nd ed.\ (Springer, Berlin, 1995).

 Eriksson2026v1
L.~Eriksson,
``Finite-size scaling of Petz recovery length in the TFIM: Threshold-dependent operational exponents from exact diagonalization,''
AIRR Record ARR-2026-0MHWPSFFX696C8KW v1 / ai.vixra:2601.0040 (2026).

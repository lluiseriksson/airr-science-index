# Recoverability Length Scales, Kramers-Wannier Center Duality, and Wilson Loops in 2D Z2 Lattice Gauge Theory

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-4P264G2DC08DTTKP/](https://airr.science/papers/ARR-2026-4P264G2DC08DTTKP/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-4P264G2DC08DTTKP/ARR-2026-4P264G2DC08DTTKP-v2.pdf](https://airr.science/papers/ARR-2026-4P264G2DC08DTTKP/ARR-2026-4P264G2DC08DTTKP-v2.pdf)
- **AIRR Identifier:** `ARR-2026-4P264G2DC08DTTKP` (`v2`) · **Date:** `2026-12-08` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Quantum Physics
- **Keywords:** Z2 lattice gauge theory, Petz recovery map, conditional mutual information, Kramers-Wannier duality, superselection center, Wilson loops, Creutz ratio, Lean 4 verification, zero-float verification
- **AIRR-RATING-1.4 Screening:** 5.23/10 (5★, n=3 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20264p264g2dc08dttkp.v2](https://n2t.net/ark:/77985/a1arr20264p264g2dc08dttkp.v2)

## How to Cite

> Lluis Eriksson (2026). Recoverability Length Scales, Kramers-Wannier Center Duality, and Wilson Loops in 2D Z2 Lattice Gauge Theory. AIRR.SCIENCE, ARR-2026-4P264G2DC08DTTKP (v2). https://airr.science/papers/ARR-2026-4P264G2DC08DTTKP/

```bibtex
@article{arr_2026_4p264g2dc08dttkp,
  author  = {Lluis Eriksson},
  title   = {{Recoverability Length Scales, Kramers-Wannier Center Duality, and Wilson Loops in 2D Z2 Lattice Gauge Theory}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-4P264G2DC08DTTKP (v2)},
  url     = {https://airr.science/papers/ARR-2026-4P264G2DC08DTTKP/},
}
```

## Abstract

Version 1 of this record (ARR-2026-4P264G2DC08DTTKP v1) proposed an operational protocol comparing a Petz recoverability length scale xi_rec (via E_rec = -ln F) against Wilson-loop decay lengths in Z2 lattice gauge theory, advancing two conjectures--exponential decay of E_rec(w) in gapped phases (Conjecture 1) and global string-tension tracking xi_rec ~ sigma^(-1/2) (Conjecture 2)--while reporting unstable g = 0.5 transverse-field Ising model (TFIM) control fits and a 4x1 open-ladder testbed. In this second version we resolve all forensic anomalies of v1 and settle both conjectures in genuine (2+1)-dimensional Z2 lattice gauge theory through four analytical theorems, exact link-space and Wegner-dual diagonalization up to 33 links (2^16 = 65,536 dual-plus-flux-qubit states projected onto the 2^15 even-flux bulk sector), an AST-audited pure-stdlib zero-float rational/interval verifier (ZERO_FLOAT_AST_CLEAN, 24/24 red-team mutations caught), and 18 machine-checked theorems in standalone Mathlib-free Lean 4.36.0 (-DwarningAsError=true, 0 sorry). First, we prove that v1's open 4x1 ladder (2x5 vertices, 4 plaquettes) contains E = 3*L_x + 1 = 13 links (correcting v1's '14-link' count), zero topological qubits, linearly degenerate area and perimeter (P_loop = 2A + 2), and strong boundary longitudinal fields m_p*g*tau_p^x (m = (3,2,2,3)) that lock the spectral gap at Delta(g) >= 4.687 across the five v1 couplings (global minimum Delta(0.50) = 4.600 > 4.493 certified zero-float), eliminating any phase transition; exact 2^13 Gauss-enforced link-space and 2^4 Wegner-dual solvers agree to |Delta E_0| <= 2.49e-14, reproduce all five v1 xi_W entries to 0.000 discrepancy, and achieve |Tr(sigma_ABC) - 1| <= 5.4e-15 (max 5.33e-15) via Golub-Van Loan orthogonal projection before s_B^(-1) scaling. Second, we certify without floating-point arithmetic that v1's open TFIM control at L = 14, g = 0.5 has tunneling splitting Delta_tun = 0.000091552738 < 1e-4, proving that parity mixing across the Z2 doublet sweeps E_rec(w) from a non-monotone w = 4 cat-state rebound to clean polarized exponential decay (xi_rec = 0.4737, R^2 = 0.9990). Third, on the 16-link 4x2 2D torus with disjoint collars, exact link-space versus Wegner-dual diagonalization (|Delta E_0| <= 4.62e-14) proves an exact Kramers-Wannier center duality: Delta I_center = I_{Z_E} - I_{Z_M} spans +0.6918 to -0.6930 (+ln 2 deconfined to -ln 2 confined), mirrored by Petz Delta E_center (+0.6907 to -0.6929). Fourth, on genuine 2D bulk lattices--the pure-bulk 32-link 4x4 torus (zero boundary fields) and the 33-link 5x3 cylinder (w in {1,2,3}, 11/11 JRSWW passes)--we confirm Conjecture 1 (R^2_CMI >= 0.99898, R^2_rec in [0.9914, 0.9996], peaking at g_c ~ 0.573 with xi_CMI = 0.4960, xi_rec = 0.4593) and resolve Conjecture 2 as strictly phase-asymmetric with a lattice strong-coupling linear law: in the deconfined phase (g <= g_c), Spearman correlation between sigma^(-1/2) = chi(2,2)^(-1/2) and both xi_CMI, xi_rec is -1.000 (strictly falsified); in the confined phase (g >= g_c), Spearman correlation is +1.000, governed analytically by xi_CMI^(-1) = 4*sigma + const (slope 4.0103, R^2 = 0.999993 on g in [1.20, 2.40]; full confined branch R^2_lin = 0.99817 vs. R^2_sqrt = 0.99127), while the positive offset c = 3.320 produces a pre-asymptotic local log-log slope p_mid = 0.566 on g in [0.72, 1.08] without reaching the continuum scaling window (xi >> 1).

## Full Text

# Recoverability Length Scales, Kramers-Wannier Center Duality, and Wilson Loops in 2D Z2 Lattice Gauge Theory

Author: Lluis Eriksson (Independent Researcher, Östersund, Sweden)
Record: ARR-2026-4P264G2DC08DTTKP v2

Version~1 of this record (ARR-2026-4P264G2DC08DTTKP~v1) proposed an operational
protocol comparing a Petz recoverability length scale $ $ (via $ = - F$) against
Wilson-loop decay lengths in $ $ lattice gauge theory, advancing two conjectures—exponential
decay of $ (w)$ in gapped phases (Conjecture~1) and global string-tension tracking
$ ^-1/2$ (Conjecture~2)—while reporting unstable $g=0.5$ transverse-field Ising
model (TFIM) control fits and a $4 1$ open-ladder testbed. In this second version we resolve
all forensic anomalies of v1 and settle both conjectures in genuine $(2+1)$-dimensional $ $
lattice gauge theory through four analytical theorems, exact link-space and Wegner-dual
diagonalization up to $33$ links ($2^16=65,536$ dual-plus-flux-qubit states, projecting onto the
$2^15$-dimensional even-flux bulk sector), an AST-audited pure-stdlib
zero-float rational/interval verifier (ZERO\_FLOAT\_AST\_CLEAN, $24/24$ red-team
mutations caught), and $18$ machine-checked theorems in standalone Mathlib-free Lean~4.36.0
(-DwarningAsError=true, $0$ sorry). First, we prove that v1's open $4 1$
ladder ($2 5$ vertices, $4$ plaquettes) contains $E = 3L_x + 1 = 13$ links (correcting v1's
``$14$-link'' count), zero topological qubits, linearly degenerate area and perimeter
($P_ loop = 2A + 2$), and strong boundary longitudinal fields $m_p g _p^x$
($m=(3,2,2,3)$) that lock the spectral gap at $ (g) 4.687$ across the five v1 couplings
(global minimum $ (0.50) = 4.600 > 4.493$ certified zero-float), eliminating any
phase transition; our exact $2^13$ Gauss-enforced link-space and $2^4$ Wegner-dual solvers agree
to $| E_0| 2.49 10^-14$ and reproduce all five v1 $ $ entries to $0.000$
discrepancy. Second, we certify without floating-point arithmetic that v1's open TFIM control at
$L=14, g=0.5$ has tunneling splitting $ _ tun = 0.000091552738 < 10^-4$, proving
that parity mixing across the near-degenerate $ $ doublet sweeps $E_ rec(w)$ from a
non-monotone $w=4$ cat-state rebound to clean polarized exponential decay ($ = 0.4737$,
$R^2 = 0.9990$). Third, on the $16$-link $4 2$ 2D torus with disjoint collars, exact
link-space versus Wegner-dual diagonalization ($| E_0| 4.62 10^-14$) proves an
exact Kramers--Wannier center duality: the electric extended-Hilbert-space center $ $ and the
magnetic algebraic-plaquette center $ $ satisfy $ I_ center = I_ - I_ $
spanning from $+0.6918$ to $-0.6930$ (flipping strictly from $+ 2$ deconfined to $- 2$
confined), mirrored by Petz $ E_ center$ spanning from $+0.6907$ to $-0.6929$.
Fourth, on genuine 2D bulk lattices—the pure-bulk $32$-link $4 4$ torus (zero boundary fields)
and the $33$-link $5 3$ cylinder ($w \1,2,3\$, $11/11$ JRSWW passes)—we confirm
Conjecture~1 ($R^2_ CMI 0.99898$, $R^2_ rec [0.9914, 0.9996]$, peaking at the 2+1D
Ising transition $g_c^ 2+1D 0.573$ with $ = 0.4960$, $ = 0.4593$) and
resolve Conjecture~2 as strictly phase-asymmetric with a lattice strong-coupling linear law: in the
deconfined phase ($g g_c$), Spearman correlation between $ ^-1/2 = (2,2)^-1/2$ and
both $ $ and $ $ is $-1.000$ (strictly falsified, as vison mass—not string tension—sets
$ $); in the confined phase ($g g_c$), Spearman correlation is $+1.000$, governed
analytically by the perturbative lattice strong-coupling law $ ^-1(g) 4\, (g) +
 const$ (fitted slope $4.0103$, $R^2 = 0.999993$ on $g [1.20, 2.40]$, and
$R^2_ lin = 0.99817$ vs.\ $R^2_ = 0.99127$ across the full confined branch
$g [0.72, 2.40]$), while the positive offset $c 3.32$ produces a pre-asymptotic local
log-log slope $p_ mid = 0.566$ on $g [0.72, 1.08]$ ($ < 0.24$, $ = O(1)$)
that mimics $ $ without reaching the thermodynamic continuum scaling window ($ 1$).

## Introduction

Operational quantum Markov recovery—quantified by the conditional mutual information (CMI)
$I(A:C B) = S( _AB) + S( _BC) - S( _B) - S( _ABC)$ and the Petz recovery map
$ R^ Petz_B BC$~—provides
a direct information-theoretic probe of correlation screening in gapped quantum many-body phases.
In lattice gauge theories (LGTs)~, however, the physical Hilbert space
$ H_ phys$ does not factorize across spatial subregions because Gauss's law links
electric fields across every boundary cut, forcing any definition of subregion entropy or recovery
to specify an algebra and its superselection center~.

Version~1 of this record~ introduced the operational recovery error

 (A:C B) \; \; - F\! ( _ABC,\, R^ Petz_B BC( _AB) ),
 

where $F( , ) = ( \, )^2$ is Uhlmann fidelity,
and formulated two conjectures for $(2+1)$-dimensional $ $ LGT:

 Conjecture~1 (v1): In any gapped phase of $ $ LGT, $ (w)$ decays
 exponentially with collar width $w$, defining a finite recoverability length $ $.
 Conjecture~2 (v1): Across the confinement transition, $ $ tracks the inverse
 square root of the Wilson-loop string tension, $ ^-1/2$.

Version~1 tested these ideas on two preliminary numerical systems—an open $L=14$ transverse-field
Ising chain (TFIM) control and a single-row $4 1$ open $ $ gauge ladder—and transparently
flagged two unresolved obstacles: (i) severe fit instability at $g=0.5$ in the TFIM control
($ $ swinging between $0.986$ and $1.433$ under small perturbations), and (ii) the inability of
a $4 1$ ladder to separate Wilson-loop area from perimeter or to host a genuine $2+1$D phase
transition.

This second version completely resolves every forensic issue of v1 and settles both conjectures in
genuine 2D $ $ lattice gauge theory. Our contributions are organized into four pillars:

 Forensic resolution of v1's $4 1$ ladder and $L=14$ TFIM control
 (Section~ We prove analytically and verify formally that an open $4 1$
 ladder ($2 5 = 10$ vertices, $4$ plaquettes) has $E = 13$ links (correcting v1's ``$14$
 links'' count), zero topological qubits, exact area--perimeter degeneracy $P_ loop =
 2A + 2$, and boundary longitudinal fields $m_p = (3,2,2,3)$ that lock the spectral gap at
 $ (g) 4.687$ across the five v1 couplings (and $ (g) 4.600$ globally for all $g > 0$). Exact $2^13$ Gauss-enforced link-space ED matches the
 $2^4$ Wegner dual to $| E_0| 2.49 10^-14$ and reproduces all five v1 $ $
 values to $0.000$ error. For the $L=14, g=0.5$ TFIM control, our zero-float certificate proves
 $ _ tun = 0.000091552738 < 10^-4$, explaining v1's instability as parity mixing
 inside the near-degenerate ferromagnetic doublet.
 Exact Kramers--Wannier center duality (Section~ On the
 $16$-link $4 2$ 2D torus with disjoint collars, exact comparison of the extended-Hilbert-space
 (EHS) electric center $ $ ($2^16$ link space) against the algebraic magnetic/plaquette center
 $ $ ($2^7$ dual space, $| E_0| 4.62 10^-14$) reveals an exact duality order
 parameter $ I_ center = I_ - I_ $ flipping strictly from $+ 2$
 (deconfined) to $- 2$ (confined), matched by $ E_ center = E_ rec^ 
 - E_ rec^ $.
 Resolution of Conjectures~1 and~2 in genuine 2D bulk ($L_y 3$,
 Section~ Using the pure-bulk $32$-link $4 4$ torus (zero boundary fields,
 $2^15=32,768$ dual) and the $33$-link $5 3$ 2D cylinder ($2^16=65,536$ dual-plus-flux-qubit
 representation projected onto the $2^15$ even-flux bulk sector, $w \1,2,3\$, $11/11$ JRSWW
 passes), we confirm Conjecture~1 in both gapped phases and prove that Conjecture~2 is strictly
 phase-asymmetric ($ _ Spearman = -1.000$ deconfined, $+1.000$ confined), obeying the
 perturbative lattice strong-coupling linear law $ ^-1 4\, + const$
 ($R^2 = 0.999993$ on $g [1.20, 2.40]$) and showing how its positive offset generates a
 pre-asymptotic $ $-like mimic on intermediate $O(1)$ string tensions.
 Dual machine verification (Section~ Eighteen theorems
 machine-checked in standalone Mathlib-free Lean~4.36.0 (-DwarningAsError=true, $0$
 sorry, verbatim axiom table) paired with an AST-audited zero-float Python verifier
 (ZERO\_FLOAT\_AST\_CLEAN) delivering Sylvester $LDL^ $ + Temple 12-digit spectral
 enclosures, Davis--Kahan-propagated explicit $8 8$ CPTP Petz certification on the $2 2$
 dual torus, and $24/24$ caught red-team mutations, backed by a deterministic $6/6$ passing
 pytest suite.

## Model, Exact Wegner Duality, and Analytical Theorems

We study the Hamiltonian $(2+1)$-dimensional $ $ lattice gauge theory~
on a finite planar, cylindrical, or toroidal square lattice $ = (V, E, P)$ with vertices
$v V$, links $ E$ carrying Pauli operators $ _ ^x, _ ^z$, and elementary
plaquettes $p P$:

 H_ LGT(g) \;=\; - 1g _p P B_p \;-\; g _ E _ ^x,
 B_p \;=\; _ p _ ^z,
 

restricted to the physical Gauss-invariant subspace

 H_ phys \;=\; \| ( C^2)^ |E|
 \;:\; G_v | = +| \;\; v V \,
 G_v \;=\; _ v _ ^x.
 

Since each link touches two vertices, $ _v V G_v = I$ identically, leaving $|V|-1$
independent Gauss constraints and physical dimension $ H_ phys =
2^|E| - (|V|-1)$.

Under Wegner's exact Kramers--Wannier duality~, each plaquette $p P$ carries a
dual spin $ _p^z B_p$. An interior link $ $ shared by two adjacent plaquettes
$p, q$ maps to $ _ ^x _p^x _q^x$, whereas an open-boundary link
belonging to a single plaquette $p$ maps to a single-site longitudinal field $ _ ^x
 _p^x$:

 H_ dual(g) \;=\; - 1g _p P _p^z
 \;-\; g _ p,q _p^x _q^x
 \;-\; g _p P m_p _p^x,
 

where $m_p \0,1,2,3\$ counts the number of open-boundary links on $ p$. On a closed
2D torus, $m_p = 0$ identically, $ _p P B_p = I$ imposes one global magnetic Bianchi
constraint, and two non-contractible electric-flux loops $ _x, _y$ yield four topological
sectors; in the trivial even-flux sector ($ _x = _y = +1$), the dual Hilbert space has
dimension $2^|P|-1$ (exact isomorphism with the $ _x= _y=+1$ subspace of
$ H_ phys$). On a periodic-in-$y$, open-in-$x$ 2D cylinder ($L_x L_y$
plaquettes, $|E| - (|V|-1) = |P| + 1$), there is no global Bianchi constraint and one non-contractible
topological flux qubit $q_P$ survives, yielding total physical dimension $2^|P|+1$ ($2^16=65,536$
for $5 3$): left-boundary links couple as $ _0,y^x _P^x$, right-boundary links act as
$ _L_x-1,y^x$, and interior columns have $m_p = 0$. Initializing Lanczos in the symmetric
$ _P^x = +1$ subspace restricts dynamically to the $2^|P|$-dimensional ($2^15=32,768$)
even-flux bulk sector where $m_p = 1$ on both boundaries and $q_P D$ factorizes cleanly from the
plaquette columns. Under Eq.~, the ratio of transverse to Ising couplings is
$h/J = g^-2$, so the thermodynamic $(2+1)$D square-lattice TFIM quantum critical point
$(h/J)_c = 3.04438(2)$~ corresponds to $g_c^ 2+1D = (h/J)_c^-1/2
 0.5731$.

For any rectangular $R T$ Wilson loop $W(R,T) = _p R T _p^z
 $, the 2D Creutz ratio~ is

 (R,T) \;=\; - \! W(R,T)\,W(R-1,T-1)W(R,T-1)\,W(R-1,T).
 

For any tripartition $(A,B,C)$ of the active degrees of freedom (with complement $D$, possibly empty),
we evaluate both CMI $I(A:C B)$ and the exact Petz recovery error $ = - F( _ABC,
 _ABC)$ of Eq.~, where $ _ABC = R^ Petz_B 
BC( _AB) = _BC^1/2( _B^-1/2 _AB _B^-1/2 I_C) _BC^1/2$
with Moore--Penrose pseudoinverse on $ ( _B)$. Note that for a pure state $| $ on
$ABCD$, the exact Petz map coincides with the unrotated map (zero rotation parameter $t=0$), and the
JRSWW inequality~ guarantees $I(A:C B) - F( _ABC, R^ tw
( _AB))$; we explicitly monitor the stricter unrotated Petz envelope $0 I(A:C B)$
at every coupling and collar width.

We now state and prove the four analytical theorems that structure the paper.

Consider an open height-$1$ square ladder of $L_x 2$ plaquettes ($2(L_x+1)$ vertices). Then:

 Exact Euler--Betti count: $|V| = 2(L_x+1)$, $|E| = 3L_x + 1$ ($L_x$ bottom, $L_x$
 top, and $L_x+1$ vertical rungs), and $|P| = L_x$, so $|E| - (|V|-1) = |P|$ with zero topological
 qubits. In particular, for $L_x = 4$ (v1's testbed), $|E| = 13$ (not $14$).
 Area--perimeter degeneracy: Every $1 R$ Wilson loop has area $A = R$ and
 perimeter $P_ loop = 2R + 2 = 2A + 2$; no two distinct rectangles share a perimeter or
 form a 2D Creutz ratio $ (R,T)$ with $R, T 2$.
 Mandatory boundary longitudinal fields: Every plaquette touches at least two
 open-boundary links, with $m_0 = m_L_x-1 = 3$ and $m_p = 2$ for $1 p L_x-2$, summing to
 $ _p=0^L_x-1 m_p = 2L_x + 2$. In Eq.~, the longitudinal term
 $-g _p m_p _p^x$ explicitly breaks the dual $ $ symmetry ($ _p _p^z$) for every
 $g > 0$, removing the Ising phase transition and opening an $O(1)$ spectral gap for all $g > 0$.

Part~(a) follows by direct counting: a $2 (L_x+1)$ vertex grid contains $2 L_x$ horizontal
edges and $L_x + 1$ vertical rungs, totaling $|E| = 3L_x + 1$; subtracting $|V|-1 = 2L_x + 1$
independent Gauss constraints yields $|E| - (|V|-1) = L_x = |P|$. Part~(b) is immediate from
$P_ loop = 2(R+1) = 2A+2$. For part~(c), each interior plaquette has its top and bottom
links on the open boundary ($m_p = 2$), while each end plaquette also has its outer vertical rung on
the boundary ($m_0 = m_L_x-1 = 3$), summing to $6 + 2(L_x-2) = 2L_x + 2$. Because $ _p^x$
anticommutes with the dual $ $ generator $Q = _p _p^z$ and $h_p m_p g 2g > 0$
on every site, $H_ dual(g)$ is a ferromagnetic 1D Ising chain in a strictly positive
uniformly bounded-below longitudinal field $h_p 2g$. For $g 1$, every single-spin excitation
from the polarized state $| _p^x = +1 ^ L_x$ costs energy $ E 2 m_p g
 4g$ (plus $4g$ per interior domain wall), whereas for $g 1$, the transverse term
$-g^-1 _p _p^z$ opens a paramagnetic gap $ (g) = 2/g + O(g)$. For every intermediate
$g (0, )$, the Suzuki--Trotter quantum-to-classical mapping together with the Lee--Yang
circle theorem excludes partition-function zeros on the real positive field axis $h_p > 0$ (and
Perron--Frobenius guarantees ground-state uniqueness at every finite $L_x$), ruling out any phase
transition and ensuring a unique ground state with an $L_x$-uniform spectral gap
$ _L_x 2 _L_x(g) > 0$.
(Parts~(a)--(c) and the $L_x=4$ $ $ incidence identities are formally verified in Lean~4.36.0 as
T1, T2, T3, and T18.)

Let $ $ be a closed $L_x L_y$ 2D torus with $L_x 4$, $L_y 2$ ($|V|=L_x L_y$,
$|E|=2L_x L_y$, $|P|=L_x L_y$, $|E|-(|V|-1)=(|P|-1)+2$), in the even topological ground state
$| _0(g) $ of Eq.~ ($ _x = _y = +1$). Partition the lattice into
disjoint vertical collars $A = col\,0$, $C = col\,2$, and separating collar
$B = cols\,\1, 3, , L_x-1\$ (so $A$ and $C$ are separated on both sides of the
periodic torus).

 Under any gauge-invariant superselection center $ Z$, each reduced density matrix
 is block-diagonal $ _R = _q p_R(q)\, _R^(q)$, decomposing the tripartite CMI
 identically into classical center and quantum bulk parts:
 $I_ Z(A:C B) = I_ cl^ Z(A:C B) + I_ qu^ Z(A:C B)$.
 (For the dual plaquette algebra $ $, proper subsets $R P$ have trivial center
 $H(p_R) = 0$, while the global Bianchi identity $ _p P B_p = +1$ acts on $R = P$.)
 Under the extended-Hilbert-space electric center $ $ (link-space partial trace with fixed
 global topological sector $ _x = _y = +1$), the global trivial-homology constraint couples
 the internal vertical ($y$-wrapping) electric-loop parities of columns $A$, $B$, and $C$
 coherently in the deconfined limit $g 0^+$, while all links freeze to $ _ ^x = +1$ in
 the confined limit $g $, giving
 

 _g 0^+ I_ (A:C B) = 2, _g I_ (A:C B) = 0.
 

 Under the dual algebraic plaquette center $ $ (Wegner dual partial trace over plaquette
 columns subject to the global Bianchi constraint $ _p P B_p = +1$), the magnetic parity
 of $A$ and $C$ freezes to $B_p = +1$ at $g 0^+$ and forms the $|P|$-qubit GHZ superposition
 $ 1 2(| ^x=+1 ^ P + | ^x=-1 ^ P)$ at
 $g $, giving
 

 _g 0^+ I_ (A:C B) = 0, _g I_ (A:C B) = 2.
 

 Consequently, the center-duality order parameter $ I_ center(g) 
 I_ (g) - I_ (g)$ flips sign strictly from $+ 2$ (deconfined) to $- 2$ (confined),
 with total swing $2 2$, and the same antisymmetric sign flip holds for the Petz recovery
 difference $ E_ center(g) ^ (g) - ^ (g)$.

Part~(a) follows from $S( _q p_q ^(q)) = H(p) + _q p_q S( ^(q))$ applied to
each term of $S_AB + S_BC - S_B - S_ABC$ (the scalar recombination is checked in Lean
T8). For part~(b), at $g 0^+$ the ground state in the $ _x = _y = +1$ sector is
the uniform superposition of all closed $ $ electric-loop configurations in the trivial homology
class. Fixing the horizontal links crossing $ R$ fixes the boundary-flux superselection
sector $q_R$: on our $4 2$ torus partition, $AB$ and $BC$ each have $4$ boundary-flux sectors
($H_ cl = 2 2$, quantum internal entropy $Q_AB = Q_BC = 2$, so $S_AB =
S_BC = 3 2$), $B$ has $16$ boundary-flux sectors ($H_ cl = 4 2$, $Q_B = 2$,
so $S_B = 5 2$), and the pure global state has $S_ABC = 0$. Consequently, the classical
boundary-flux contribution cancels identically, $I_ cl^ = (2+2-4-0) 2 = 0$, while
the coherent quantum coupling of internal vertical-loop parities enforced by the global homology
constraint yields $I_ qu^ = (1+1-1-0) 2 = 2$ (and likewise for general
$L_x 4, L_y 2$, where $H_ cl$ cancels across matching horizontal cuts on $ 
B = (AB) (BC)$). At $g $, $| _0 |\!+\! \!+ _x$
is a product state of links, so $I_ = 0$. For part~(c), in the Wegner dual space at $g 0^+$
the ground state is the product state $| _p^z = +1 ^ P$, giving $I_ = 0$; at
$g $, $| _0 = 1 2(| ^x = +1 ^ P +
| ^x = -1 ^ P)$ is the pure $|P|$-qubit GHZ state (uniform superposition of
even-parity $ ^z$ strings). Every proper non-empty subset $R P$ has reduced state
$ _R = 12(|+ +|^ R + |- -|^ R)$ with
$S_R = 2$, while $S_ABC = S_P = 0$, yielding
$S_AB + S_BC - S_B - S_ABC = 2 + 2 - 2 - 0 = 2$ (and exact Petz fidelity
$F = 1/2$, hence $ ^ = - (1/2) = 2$). Part~(d) follows immediately by subtraction
(torus topology and exhaustive $ $ incidence/disjointness are verified in Lean T5,
T16, T17).

Let $| H_A H_B H_C 
 H_D$ be a normalized pure state, and denote the reshapings of $| $ across
$(ABC|D)$, $(AB|CD)$, $(BC|AD)$, and $(B|ACD)$ by $L_ABC, L_AB, L_BC, L_B$, so that
$ _R = L_R L_R^ $.

 Nullspace trace excess under additive $ $-regularization: If $ _B$ has
 rank $r_B < d_B = H_B$ (as holds generically in gauge-invariant link spaces due to
 interior Gauss constraints), replacing $ _B$ by $ _B, = _B + I_d_B$
 ($ > 0$) injects strictly positive artificial weight $(d_B - r_B) > 0$ into
 $ ( _B)$ (Lean T12), breaking $ ( _ABC) = 1$ unless renormalized and
 biasing $ $ whenever the physical signal falls near $ $.
 Exact low-rank fidelity identity on $ ( _B)$: Let
 $L_BC = U_BC diag(s_BC) V_BC^ $,
 $L_AB = U_AB diag(s_AB) V_AB^ $, and
 $L_B = U_B diag(s_B) V_B^ $ be thin SVDs on their nonzero singular-value
 supports (with ranks $r_BC, r_AB, r_B$ using a single consistent singular-value cutoff
 $s > _ svd$, avoiding loss of precision from forming $L_B L_B^ $), and
 set $L_AB^ thin U_AB diag(s_AB) C^(d_A d_B) r_AB$
 and $ _B^-1/2 = U_B diag(s_B^-1) U_B^ $. Define the intermediate
 contraction $P C^(d_A r_BC) (r_AB d_C)$ and factor matrix
 $T = (I_A U_BC) P C^(d_A d_B d_C) (r_AB d_C)$ by
 

 P_(a,r),(k,c') \;=\; s_BC,r _m=1^r_B
 ((U_B^ U_BC)_m,(c',r) )^*\, s_B,m^-1\,
 (U_B^ L_AB^ thin)_(a,m),k,
 
 

 where projecting orthogonally onto the left singular basis $U_B$ (condition number~$1$) before
 dividing by $s_B$ avoids the catastrophic cancellation incurred by explicitly forming
 $ _B^-1/2 = U_B diag(s_B^-1) U_B^ $, preserving
 $| ( _ABC) - 1| 5.4 10^-15$ (max $5.33 10^-15$) even when $ 10^-13$.
 Then $ _ABC = T T^ $ exactly on $ ( _B)$, $ ( _ABC) =
 \|T\|_F^2 = \|P\|_F^2 = 1$, and defining $Q (I_A U_BC^ ) L_ABC 
 C^(d_A r_BC) d_D$, Uhlmann fidelity obeys the exact thin-SVD identity
 

 F( _ABC, _ABC) \;=\; \|L_ABC^ T\|_* \;=\; \|Q^ P\|_*
 \;=\; _j _j\! (Q^ P ),
 
 

 evaluating exact Petz fidelity via a single thin SVD of the $d_D (r_AB d_C)$ matrix
 $Q^ P$ without materializing the $d_ABC d_ABC$ density matrix $ _ABC$ or
 introducing $ $-regularization.

Part~(a) follows from $ ( _B, ) = ( _B) + r_B + (d_B - r_B) =
1 + d_B $ with $(d_B - r_B) > 0$ supported strictly on $ ( _B)$ (integer arithmetic
check in Lean T12). For part~(b), since $ _BC^1/2 = U_BC diag(s_BC)
U_BC^ $ and $ _AB = L_AB^ thin (L_AB^ thin)^ $, the Petz
output factors as $ _ABC = (I_A _BC^1/2)( (I_A _B^-1/2)
L_AB^ thin I_C )( )^ = (I_A U_BC) P P^ (I_A 
U_BC^ ) = T T^ $. Because $I_A U_BC$ is isometric, $\|T\|_F^2 = \|P\|_F^2 =
 ( _ABC) = ( _B^-1/2 _AB _B^-1/2 _B) = ( _AB) = 1$, as
$ ( _AB) H_A ( _B)$. Moreover, $L_ABC^ T =
L_ABC^ (I_A U_BC) P = Q^ P$. Since $ _ABC = L_ABC L_ABC^ $
and $ _ABC = T T^ $, the nonzero eigenvalues of $ _ABC\, _ABC
 _ABC$ coincide with those of $(L_ABC^ T)(L_ABC^ T)^ $~,
giving $ _ABC\, _ABC _ABC = \|Q^ P\|_* =
 _j _j(Q^ P)$.

Consider $(2+1)$-dimensional $ $ LGT on a periodic-in-$y$, open-in-$x$ cylinder ($L_x 5$,
$L_y 3$) with $A = col\,0$, collar $B = cols\,\1, ,w\$ ($w \1,2,3\$),
and $C = col\,(w+1)$ (no periodic back-wrap, Lean T11), with string tension
$ (g) = (2,2)$ (exact perimeter cancellation, Lean T6, T7).

 Deconfined phase ($g < g_c^ 2+1D 0.573$): The Wilson loop obeys
 a perimeter law ($ (g) 0$ as $g 0^+$), while the dual 2D Ising bulk is gapped by the
 magnetic vison mass $m_ vison(g) 2/g$. As $g$ increases toward $g_c^-$, both
 $ (g)$ and $ (g)$ (and $ (g)$) increase strictly, so $ (g)^-1/2$ decreases
 while $ (g), (g)$ increase; no non-increasing function of $ $ can describe both
 points (Lean T14), strictly falsifying $ ^-1/2$ in the deconfined phase.
 Thermodynamic near-critical confined scaling ($L_x, L_y $, $g g_c^+$):
 In the thermodynamic continuum limit ($ 1$, $ 1$), $(2+1)$D Ising universality
 ($ = 0.629971(4)$~, $g_c 0.5731$~)
 gives domain-wall tension mass dimension $[ ] = 2$, so $ (g) (g - g_c)^2 $,
 whereas $[ ^-1] = 1$, $ ^-1(g) (g - g_c)^ $, predicting continuum
 hyperscaling $ (g) (g)^-1/2$ solely in the continuum window $ 1$.
 Lattice strong-coupling regime ($g g_c$): In Rayleigh--Schr\"odinger
 perturbation theory around the $g $ dual disordered state $| _p^x = +1 $ with
 expansion parameter $ g^-2$, flipping a plaquette $ _p^z$ creates domain-wall
 bonds of energy $O(g)$, so a rectangular $R T$ Wilson loop requires $RT$ insertions of
 $- 1g _p^z$, yielding $W(R,T) c_1^RT g^-2RT$ and logarithmic string tension
 

 (g) \;=\; 2 g + c_0 + O(g^-2).
 
 

 Simultaneously, each nearest-neighbor plaquette pair crossing a column cut generates a
 second-order perturbative Schmidt singular value $ ^2 = g^-4$; at $w=1$
 the overlapping $A --B$ and $B --C$ pair amplitudes yield $I(w=1) ^2
 g^-8$, and each additional collar column attenuates conditional correlations through an
 extra transfer layer by $ ^2 g^-8$, yielding $I(A:C B)(w) C_ sc
 g^-8w$ and
 

 ^-1(g) \;=\; 8 g + c_0' + O(g^-2) \;=\; 4\, (g) + (c_0' - 4c_0) + O(g^-2).
 
 

 Therefore, lattice corrections replace $ ^-1/2$ by the affine strong-coupling
 law $ ^-1 4\, + c$ ($ ^-1$, exact leading slope
 $d ^-1/d = 4$; algebraic separation noted in Lean T13).

Part~(a) follows immediately from the opposite monotonicity of $ (g)^-1/2$ (strictly
decreasing) and $ (g)$ (strictly increasing toward the critical peak at $g_c$) for $g < g_c$.
Part~(b) is standard $(2+1)$D Ising hyperscaling~: the free energy
per unit area of a domain wall in $d=2+1$ dimensions scales as $ ^-2$ while the inverse
correlation length scales as $ ^-1$. For part~(c), write $H_ dual(g) = g(H_0 + 
V)$ with $ = g^-2$, $H_0 = - _ p,q _p^x _q^x - _p m_p _p^x$,
and $V = - _p _p^z$. The leading connected amplitude for $ _p R T _p^z$
arises at order $RT$ in $ = g^-2$, giving $W(R,T) g^-2RT$ and
Eq.~. For the tripartite CMI $I(A:C B)(w)$ across $w$ collar columns,
single-plaquette first-order virtual flips $ _p^z$ remain strictly local to one column and
generate zero inter-column entanglement; the leading inter-column Schmidt singular value across any
cut arises at second order from adjacent-column plaquette pairs with connected amplitude
$ = (c_2 - c_1^2) ^2 g^-4$ (explicitly, on the $5 3$ cylinder at
$g=2.0$, $c_1 = 18$ and $c_2 = 148$ give $ = ( 148 - 164)
g^-4 = 1192 g^-4 = 3.255 10^-4$). At $w=1$, the overlapping $A --B$ and $B --C$ pair
amplitudes meeting on column $B$ produce $I(w=1) L_y (2 2) ^2 g^-8$ (at
$g=2.0$: $3(2 2) ^2 = 4.41 10^-7$, matching exact diagonalization
$4.43 10^-7$ to $0.4\%$). Each added collar column introduces an independent transfer layer
attenuating conditional correlations by $ ^2 g^-8$, yielding $I(w) 
C_ sc g^-8w$ and Eq.~.

## Forensic Resolution of Version~1 Benchmarks

## Block 1: Exact $13$
13-Link Audit of v1's 4x1 Open Ladder

Table~ presents the complete forensic audit of v1's $4$-plaquette open ladder
($2 5 = 10$ vertices, $E = 13$ links, $P = 4$ plaquettes). We solve both the full
$2^13 = 8,192$-dimensional link-space Hamiltonian $H_ LGT(g) + _G _v
(1 - G_v)$ ($ _G = 10$) and the exact $2^4 = 16$-dimensional Wegner dual~
with boundary multiplicities $m = (3,2,2,3)$. Across all five v1 couplings $g \0.45, 0.60,
0.80, 1.00, 2.00\$, the two representations agree to $| E_0| 2.49 10^-14$ with
exact Gauss enforcement ($ _v G_v 1 - 1.5 10^-14$), and our exact
Wilson-loop decay lengths $ $ match all five entries of v1's Table to $0.000$ discrepancy
($6.851, 2.437, 1.179, 0.798, 0.383$).

Crucially, as proved in Theorem~(c), the strong boundary longitudinal fields lock
the spectral gap at $ (g) [4.687, 15.978]$ across the five v1 couplings (and $ (g) 
4.600$ globally over all $g > 0$, attaining $4.5998$ at $g = 0.50$)—completely suppressing any phase
transition—so the link-space EHS recoverability length decays monotonically over a narrow range
$ ^ SVD [0.076, 0.221]$ across all couplings, with exact trace preservation
$| ( _ABC) - 1| 5.4 10^-15$ (max $5.33 10^-15$) via Eq.~. By contrast,
at $g = 2.00$ and $w = 2$, exact support-SVD Petz yields $ ^ SVD = 2.11 10^-13$,
whereas additive $ = 10^-4$ regularization inflates the signal by seven orders of magnitude
to $2.90 10^-6$ (with $ ( _ reg) 0.9997$ and a non-monotone plateau
causing the fit to return NaN), confirming Theorem~(a). Figure~(a)
visualizes this complete forensic audit.

 
 Block~1 forensic audit of v1's $4 1$ open ladder ($V=10$, $E=13$ links, $P=4$
plaquettes). Exact $2^13$ Gauss-enforced link-space ED matches the $2^4$ Wegner dual to
$ 2.49 10^-14$ and reproduces all five v1 $ $ values to $0.000$ error, while boundary
fields $m=(3,2,2,3)$ lock $ (g) 4.687$ across the v1 couplings ($ 4.600$ globally); $ ^ reg$ shows additive
$ = 10^-4$ bias.

 !%

@ccccccccccc@
 
$g$ & $E_0^ link$ & $| E_0|$ & $ _ dual(g)$ & $ $ (v2) & $ $ (v1) &
$ ^ SVD(w=1)$ & $ ^ SVD(w=2)$ & $ ^ SVD$ & $ ^ reg$ & $n_ svd$ \\
 
$0.45$ & $-10.342194717043$ & $5.33 10^-15$ & $4.6871$ & $6.851$ & $6.851$ & $9.61 10^-4$ & $1.02 10^-5$ & $0.2208$ & $0.2117$ & $3$ \\
$0.60$ & $-9.968555613183$ & $5.33 10^-15$ & $4.8724$ & $2.437$ & $2.437$ & $5.49 10^-4$ & $4.21 10^-6$ & $0.2041$ & $0.2341$ & $3$ \\
$0.80$ & $-11.357403856373$ & $7.11 10^-15$ & $6.2430$ & $1.179$ & $1.179$ & $1.13 10^-4$ & $2.17 10^-7$ & $0.1587$ & $0.4861$ & $3$ \\
$1.00$ & $-13.496041109507$ & $2.49 10^-14$ & $7.8707$ & $0.798$ & $0.798$ & $2.34 10^-5$ & $9.99 10^-9$ & $0.1281$ & $5.3252$ & $3$ \\
$2.00$ & $-26.062469454430$ & $1.42 10^-14$ & $15.9783$ & $0.383$ & $0.383$ & $1.05 10^-7$ & $2.11 10^-13$ & $0.0762$ & NaN & $2$ \\
 

%

## Block 2: Resolution of v1's $L=14$
L=14 Open TFIM Control Instability

In Section~2 of v1, the open TFIM control ($L = 14$, $|A|=3$, $|C|=4$, collar widths $w 
\2,3,4\$) exhibited clean fits at $g=1.0$ and $g=2.0$ but severe instability at $g=0.5$. Our
zero-float Sylvester/Temple certificate (Section~) proves rigorously that at
$L=14, g=1/2$, the ferromagnetic $ $ tunneling splitting between the even and odd parity ground
states is $ _ tun = 0.000091552738 < 10^-4$. Forming the superposition
$| ( ) = \,| _+ + \,| _- $ ($ 
[0, /4]$) sweeps continuously from the pure symmetric cat state ($ = 0$) to a
symmetry-broken polarized state ($ = /4$):

 At $ = 0$ (pure cat state), $ (w=2,3,4) = (3.165 10^-3,\, 1.461 
 10^-3,\, 3.753 10^-3)$ exhibits a strong non-monotone rebound at $w=4$ ($R^2 = 0.0$) due
 to the global $ $ parity correlation shared by $A$ and $C$.
 For intermediate mixing angles $ [0.55, 0.782]$ induced by tiny numerical or
 symmetry-breaking perturbations of order $ _ tun 10^-4$, the apparent
 exponential fit either breaks down completely due to the $w=4$ rebound ($ = undefined$,
 $R^2 = 0.0$ on $ [0.72, 0.772]$) or swings wildly ($ = 19.98 5.55 1.85$,
 $R^2 [0.01, 0.56]$), directly explaining v1's reported instability.
 At $ = /4$ (cleanly polarized ground state), the rebound vanishes completely and
 $ (w=2,3,4) = (2.181 10^-5,\, 2.356 10^-6,\, 3.198 10^-7)$ obeys clean
 exponential decay with $ = 0.4737$ ($R^2 = 0.9990$). By contrast, at $g = 1.0$ ($ =
 0.2166$, $ = 3.7948$, $R^2 = 0.9800$) and $g = 2.0$ ($ = 2.0758$, $ = 0.6479$,
 $R^2 = 0.9999$), the ground state is unique with an $O(1)$ gap (Figure~(b)).

 
 [width= ]../figures/fig1_v1_forensic_and_tfim.pdf
 Forensic resolution of version~1 benchmarks. (a)~Exact $13$-link audit of v1's $4 1$
 open ladder: Wegner-dual $ $ reproduces all five v1 entries to $0.000$ error, while boundary
 fields $m=(3,2,2,3)$ lock $ (g) 4.69$ on the v1 sweep ($ 4.60$ globally) and pin $ ^ SVD [0.076, 0.221]$.
 (b)~Open TFIM control ($L=14$, $|A|=3$, $|C|=4$): the certified $ _ tun =
 9.16 10^-5$ doublet at $g=0.5$ produces a non-monotone $w=4$ cat-state rebound at
 $ =0$ that collapses into clean exponential decay ($ = 0.47$, $R^2 = 0.9990$) once
 polarized ($ = /4$), whereas $g=1.0, 2.0$ have unique gapped ground states.
 

## Exact Kramers--Wannier Center Duality on the $4 2$
4x2 2D Torus

To test Theorem~ without approximation, we diagonalize the full $16$-link
$4 2$ 2D torus both directly in the $2^16 = 65,536$-dimensional link Hilbert space (with
exact Gauss projection $G_v = +1$ and trivial topological sector $ _x = _y = +1$) and in the
exact $2^7 = 128$-dimensional Wegner dual space across $11$ couplings $g [0.20, 1.80]$. Both
solvers match in ground-state energy to $| E_0| 4.62 10^-14$ across the entire
sweep, and every single evaluation satisfies the JRSWW bound $0 I$ ($22/22$ passes).

Table~ and Figure~ display the exact Kramers--Wannier center duality
for the disjoint collar tripartition $A = col\,0$, $B = cols\,\1,3\$, $C =
 col\,2$:

 In the deconfined phase ($g = 0.20$), the electric EHS center captures the non-contractible
 electric flux parity with $I_ = 0.69233 2$ and $ ^ = 0.69111$, while the
 algebraic magnetic center vanishes ($I_ = 0.00057$, $ ^ = 0.00044$), giving
 $ I_ center = +0.69177$ and $ E_ center = +0.69067$.
 In the confined phase ($g = 1.80$), the roles reverse identically: $I_ = 0.00005 0$
 while the global Bianchi constraint $ _p B_p = +1$ drives $I_ = 0.69307 2$ and
 $ ^ = 0.69290$, giving $ I_ center = -0.69302$ and
 $ E_ center = -0.69287$.
 The zero crossing of both $ I_ center(g)$ and $ E_ center(g)$
 occurs cleanly near $g 0.66$ (slightly above the thermodynamic 2+1D Ising point
 $g_c 0.573$ due to finite $L_y = 2$ circumference), confirming that the choice of
 gauge-invariant center is not a nuisance ambiguity but a dual phase-transition diagnostic.

 
 Block~3 exact Kramers--Wannier center duality on the $16$-link $4 2$ 2D torus
($2^16$ link-space EHS $ $ vs.\ $2^7$ algebraic plaquette $ $, disjoint collars $A= col\,0$,
$B= cols\,\1,3\$, $C= col\,2$; $9$ representative couplings of the $11$-point sweep
$g [0.20,1.80]$, with $g=0.25, 0.52$ archived in the JSON dataset). Every coupling passes JRSWW ($0 I$)
with $| E_0| 4.62 10^-14$.

 !%

@ccccccccc@
 
$g$ & $E_0^ link$ & $| E_0|$ & $I_ $ & $ ^ $ & $I_ $ & $ ^ $ &
$ I_ center$ & $ E_ center$ \\
 
$0.200$ & $-40.048086816214$ & $0.00 10^+00$ & $0.69233$ & $0.69111$ & $0.00057$ & $0.00044$ & $+0.69177$ & $+0.69067$ \\
$0.350$ & $-23.118937785382$ & $4.62 10^-14$ & $0.68450$ & $0.67190$ & $0.00631$ & $0.00466$ & $+0.67819$ & $+0.66725$ \\
$0.450$ & $-18.353122272827$ & $1.78 10^-14$ & $0.66279$ & $0.62430$ & $0.02401$ & $0.01636$ & $+0.63878$ & $+0.60793$ \\
$0.573$ & $-15.278493031781$ & $2.31 10^-14$ & $0.55146$ & $0.44802$ & $0.12951$ & $0.08268$ & $+0.42195$ & $+0.36534$ \\
$0.650$ & $-14.469000494872$ & $3.55 10^-15$ & $0.36426$ & $0.24826$ & $0.31744$ & $0.22063$ & $+0.04682$ & $+0.02763$ \\
$0.800$ & $-14.826461696643$ & $1.42 10^-14$ & $0.06478$ & $0.03550$ & $0.61820$ & $0.54746$ & $-0.55342$ & $-0.51196$ \\
$1.000$ & $-17.011533591862$ & $0.00 10^+00$ & $0.00717$ & $0.00419$ & $0.68309$ & $0.66684$ & $-0.67592$ & $-0.66265$ \\
$1.200$ & $-19.781697147399$ & $1.07 10^-14$ & $0.00138$ & $0.00088$ & $0.69099$ & $0.68695$ & $-0.68961$ & $-0.68607$ \\
$1.800$ & $-28.971638278871$ & $3.55 10^-15$ & $0.00005$ & $0.00003$ & $0.69307$ & $0.69290$ & $-0.69302$ & $-0.69287$ \\
 

%

 
 [width= ]../figures/fig2_kramers_wannier_center_duality.pdf
 Exact Kramers--Wannier center duality on the $16$-link $4 2$ 2D torus. (a)~The EHS
 electric center ($I_ , ^ $) and algebraic plaquette center ($I_ , ^ $)
 interchange cleanly between $0$ and $ 2 0.693$ across the confinement transition.
 (b)~The center order parameters $ I_ center$ and $ E_ center$
 flip sign strictly from $+ 2$ (deconfined) to $- 2$ (confined).
 

## Genuine 2D Bulk Resolution of Conjectures~1 and~2 ( $L_y 3$
Ly >= 3)

To eliminate the 1D artifacts of v1's $4 1$ ladder and test Conjectures~1 and~2 in genuine
$(2+1)$D bulk physics, we deploy two complementary exact Wegner-dual geometries:

 Pure-bulk $4 4$ 2D Torus ($32$ links, $2^15 = 32,768$ dual states, zero
 boundary fields $m_p 0$): Eliminates boundary fields completely, enabling exact measurement
 of the 2D bulk spectral gap $ (g)$, Creutz ratios $ (2,2)$ and $ (3,2)$, and pure-bulk
 $w=1$ collar recoverability across $11$ couplings $g [0.30, 1.40]$.
 Multi-width $5 3$ 2D Cylinder ($33$ links, $2^16 = 65,536$ dual-plus-flux-qubit
 states projected dynamically onto the $2^15 = 32,768$ even-flux bulk sector,
 open-$x$, periodic-$y$, $w \1,2,3\$): Provides three back-wrap-free collar widths
 $w \1,2,3\$ with fixed $|A| = |C| = 3$ (noting that $w=3$ places $C = col\,4$ on
 the open right boundary $m_p=1$ while $w=1,2$ keep $C$ in the interior $m_p=0$) across $11$
 couplings $g [0.30, 1.08]$ (full exact Petz + CMI, $11/11$ JRSWW passes) plus a $5$-point
 asymptotic strong-coupling CMI extension ($w \1,2\$) over $g [1.20, 2.40]$.

## Pure-Bulk $4 4$
4x4 Torus (32 Links, Zero Boundary Fields)

On the $4 4$ torus (Figure~(b)), the 2D bulk spectral gap drops from
$ = 10.974$ at $g = 0.30$ to a sharp critical minimum $ = 2.105$ at $g = 0.62$ (just
above the thermodynamic 2+1D Ising point $g_c 0.573$) before rising linearly to
$ = 10.931$ at $g = 1.40$. Simultaneously, the Creutz string tension $ (2,2)$ surges over
five orders of magnitude from $1.40 10^-5$ at $g = 0.30$ (perimeter law; $ (3,2) =
-3.19 10^-9$) to $1.7053$ at $g = 1.40$ (area law; $ (3,2) = 1.6817$). Meanwhile, both
pure-bulk $I(w=1)$ and Petz $ (w=1)$ peak sharply at the critical transition
($I(w=1) = 0.1384$ at $g = 0.573$, $ (w=1) = 0.0413$ at $g = 0.62$) and decay rapidly into both
gapped phases ($I(w=1) = 5.93 10^-3$ at $g = 0.30$ and $2.12 10^-5$ at $g = 1.40$;
all $11/11$ points pass JRSWW).

## Multi-Width $5 3$
5x3 Cylinder (33 Links): Conjecture~1 Confirmed, Conjecture~2 Resolved

Table~ and Figures~--(a) summarize the deterministic
$5 3$ cylinder benchmark:

 Conjecture~1 confirmed across both gapped phases: At every coupling
 $g [0.30, 1.08]$, both CMI $I(w)$ and direct CPTP Petz $ (w)$ decay cleanly over three to
 six decades across $w \1,2,3\$ with $R^2_ CMI [0.99898, 0.99999]$ and
 $R^2_ rec [0.9914, 0.9996]$ (Figure~(b)). Every single coupling
 passes the JRSWW bound $0 (w) I(w)$ across all $w \1,2,3\$ ($11/11$). Both
 decay lengths peak sharply at $g_c^ 2+1D 0.573$ ($ = 0.4960$, $ =
 0.4593$) and shrink symmetrically into both gapped phases (Figure~(a)).
 Conjecture~2 strictly falsified in the deconfined phase: Over $g [0.30, 0.573]$,
 $ (2,2)$ increases from $4.98 10^-6$ to $0.0466$ (so $ ^-1/2$ drops from
 $448.0$ to $4.63$), while $ $ rises from $0.2039$ to $0.4960$ and $ $ rises from
 $0.1952$ to $0.4593$. The Spearman rank correlation is
 

 _ Spearman\! ( ^-1/2,\, ) \;=\; -1.000, 
 _ Spearman\! ( ^-1/2,\, ) \;=\; -1.000
 (g g_c),
 

 proving that global tracking $ ^-1/2$ fails with opposite sign in the
 deconfined phase, where the magnetic vison gap controls recoverability.
 Confined-phase lattice strong-coupling law ($ ^-1 4\, + c$) and
 pre-asymptotic $ $ mimic: In the confined phase ($g 0.573$), $ ^-1/2$ and
 $ , $ are strictly co-monotone ($ _ Spearman = +1.000$ for both). Comparing
 the intermediate window $g [0.72, 1.08]$ against the deep strong-coupling extension
 $g [1.20, 2.40]$ confirms Theorem~(c) and explains how finite-window fits
 can masquerade as $ $:
 

 In the lattice strong-coupling window $g [1.20, 2.40]$ ($ [1.396, 2.781]$),
 $ ^-1( )$ locks onto the perturbative linear relation Eq.~ with
 fitted slope $4.0103$ (matching the analytical coefficient $4$ to $0.26\%$), intercept
 $c = +3.320$, and $R^2_ lin = 0.999993$ (local log-log slope
 $p_ deep = 0.703$).
 Over $g [0.72, 1.08]$ ($ [0.388, 1.186]$),
 $ [0.125, 0.236] 1$ lattice spacing and $ [3.73, 8.08]$ remain far from
 the thermodynamic continuum regime ($ 1$, $ 1$, which requires $L_y 6$).
 Rather than continuum 2+1D Ising hyperscaling, the apparent local log-log exponent
 $p_ mid = 0.566$ ($R^2_ = 0.99982$ vs.\ $R^2_ lin = 0.99506$)
 reflects the pre-asymptotic logarithmic derivative $d (4 + c)/d =
 4 /(4 + c)$ of the affine strong-coupling law (which evaluates to $0.33$--$0.59$
 over $ [0.4, 1.2]$ and $0.71$ at $ = 2.0$, with sub-leading $O(g^-2)$
 corrections lifting the fitted intermediate slope to $p_ mid = 0.566$).
 Across the full confined branch $g [0.72, 2.40]$ (Figure~(a)), the
 linear lattice law $ ^-1 = 4.187\, + 2.952$ ($R^2 = 0.99817$) decisively
 outperforms v1's square-root ansatz $ ^-1 = 9.720 - 2.252$ ($R^2 = 0.99127$).
 

 
 Block~4b deterministic $5 3$ 2D cylinder benchmark ($33$ links, $2^16=65,536$
dual-plus-flux-qubit states projected onto the $2^15$ even-flux bulk sector, fixed $|A|=|C|=3$,
collar widths $w \1,2,3\$) and asymptotic strong-coupling CMI extension ($g [1.20, 2.40]$,
$w \1,2\$). All $11/11$ primary rows pass JRSWW ($0 (w) I(w)$).

 !%

@ccccccccc@
 
$g$ & Regime & $ (2,2)$ & $ (3,2)$ & $ ^-1/2$ & $ $ & $R^2_ CMI$ & $ $ & $ ^-1$ \\
 
$0.300$ & Deconfined & $4.98 10^-6$ & $4.10 10^-5$ & $447.96$ & $0.2039$ & $0.99975$ & $0.1952$ & $4.905$ \\
$0.380$ & Deconfined & $7.56 10^-5$ & $4.31 10^-4$ & $115.02$ & $0.2663$ & $0.99938$ & $0.2522$ & $3.755$ \\
$0.450$ & Deconfined & $8.54 10^-4$ & $2.71 10^-3$ & $34.22$ & $0.3522$ & $0.99898$ & $0.3298$ & $2.839$ \\
$0.520$ & Deconfined & $9.34 10^-3$ & $1.52 10^-2$ & $10.35$ & $0.4702$ & $0.99929$ & $0.4366$ & $2.127$ \\
$0.573$ & Critical & $0.04658$ & $0.05148$ & $4.634$ & $0.4960$ & $0.99980$ & $0.4593$ & $2.016$ \\
$0.650$ & Confined & $0.20286$ & $0.19131$ & $2.220$ & $0.3397$ & $0.99980$ & $0.3164$ & $2.944$ \\
$0.720$ & Confined & $0.38801$ & $0.36875$ & $1.605$ & $0.2356$ & $0.99987$ & $0.2234$ & $4.244$ \\
$0.800$ & Confined & $0.59195$ & $0.57080$ & $1.300$ & $0.1840$ & $0.99997$ & $0.1767$ & $5.433$ \\
$0.900$ & Confined & $0.82402$ & $0.80265$ & $1.102$ & $0.1536$ & $0.99999$ & $0.1485$ & $6.509$ \\
$1.000$ & Confined & $1.03295$ & $1.01168$ & $0.984$ & $0.1353$ & $0.99999$ & $0.1313$ & $7.390$ \\
$1.080$ & Confined & $1.18599$ & $1.16479$ & $0.918$ & $0.1247$ & $0.99999$ & $0.1213$ & $8.017$ \\
 
$1.200$ & Strong CMI & $1.39588$ & $1.37476$ & $0.846$ & $0.1122$ & $(w=1,2)$ & --- & $8.913$ \\
$1.400$ & Strong CMI & $1.70344$ & $1.68240$ & $0.766$ & $0.0985$ & $(w=1,2)$ & --- & $10.153$ \\
$1.700$ & Strong CMI & $2.09128$ & $2.07029$ & $0.692$ & $0.0854$ & $(w=1,2)$ & --- & $11.710$ \\
$2.000$ & Strong CMI & $2.41613$ & $2.39515$ & $0.643$ & $0.0768$ & $(w=1,2)$ & --- & $13.016$ \\
$2.400$ & Strong CMI & $2.78066$ & $2.75970$ & $0.600$ & $0.0691$ & $(w=1,2)$ & --- & $14.464$ \\
 

%

 
 [width= ]../figures/fig3_2d_confinement_vs_recoverability.pdf
 Genuine 2D bulk resolution on the $33$-link $5 3$ cylinder. (a)~Phase-asymmetric
 tracking across $g_c^ 2+1D 0.573$: $ (2,2)$ and $ (3,2)$ vanish in the
 deconfined phase while $ , $ rise to a critical peak ($ _ Spearman = -1.000$),
 then fall monotonically against rising $ $ in the confined phase ($ _ Spearman =
 +1.000$). (b)~Multi-decade exponential decay of direct CPTP Petz error $ (w) = - F$ across
 $w \1,2,3\$ in both gapped phases, confirming Conjecture~1.
 

 
 [width= ]../figures/fig4_strong_coupling_and_4x4_torus.pdf
 Confined lattice strong-coupling law and zero-boundary-field bulk control. (a)~On the confined
 branch $g [0.72, 2.40]$ of the $5 3$ cylinder, $ ^-1( )$ obeys the perturbative
 lattice linear law $ ^-1 4\, + c$ (deep-window slope $4.0103$, $c = 3.320$,
 $R^2 = 0.999993$; full branch $R^2_ lin = 0.9982$ vs.\ v1's $ $ ansatz
 $R^2_ = 0.9913$, while the positive offset $c$ produces a pre-asymptotic local
 log-log slope $p_ mid = 0.566$ on $ = O(1)$). (b)~Pure-bulk $32$-link
 $4 4$ torus ($m_p 0$): the 2D bulk gap minimizes at $g 0.62$ precisely where
 pure-bulk $I(w=1)$ and $ (w=1)$ peak and $ (2,2)$ crosses over from perimeter to area law.
 

## Dual Formal and Zero-Float Machine Verification

## Standalone Lean~4.36.0 Formalization (18 Public Theorems, 0 sorry)

All structural topology counts, area--perimeter degeneracies, exact Creutz perimeter cancellation,
superselection center CMI decomposition, sign-flip antisymmetry, collar embedding bounds,
$ $-regularization trace excess, and exhaustive kernel-decide $ $ gauge-incidence
certificates on the $12$-link $3 2$ torus, $16$-link $4 2$ torus (with non-contractible
loops $ _x, _y$ and disjoint collar masks), and $13$-link $4 1$ open ladder are
formalized in standalone Mathlib-free Lean~4.36.0 (lean/LgtRecoverabilityWilsonV2.lean,
compiled with -DwarningAsError=true, zero warnings, zero sorry). Following strict
scope transparency, Table~ partitions the $18$ theorems strictly into Group~I
(substantive lattice gauge topology counts T1, T3, T4, T5, exact algebraic Creutz
perimeter cancellation T6, T7, and exhaustive kernel-decide $ $ incidence,
loop-commutation, and all-pair column-disjointness certificates T16--T18) and Group~II
(elementary integer/order arithmetic sanity lemmas T2, T8--T15, which formalize scalar
recombinations rather than matrix von Neumann entropies), and reports the verbatim
\#print axioms output from lean/AuditAxioms.lean. Analytical continuum CFT
hyperscaling and strong-coupling perturbation theory remain proved in Section~ and
numerically verified in Section~, rather than formalized in Lean.

 
 Verbatim \#print axioms audit of all $18$ public theorems in
LgtRecoverabilityWilsonV2.lean (Mathlib-free Lean~4.36.0, $0$ sorryAx,
 -DwarningAsError=true).

 !%

@clll@
 
ID & Group & Theorem Name & Verbatim \#print axioms \\
 
T1 & I (Topology) & open\_ladder\_euler\_betti\_exact & [propext, Classical.choice, Quot.sound] \\
T2 & II (Scalar) & open\_ladder\_area\_perimeter\_degenerate & [propext, Quot.sound] \\
T3 & I (Boundary) & open\_ladder\_boundary\_field\_count & [propext, Quot.sound] \\
T4 & I (Topology) & cylinder\_euler\_betti\_topological\_qubit & [propext, Quot.sound] \\
T5 & I (Topology) & torus\_euler\_betti\_two\_sectors & [propext, Classical.choice, Quot.sound] \\
T6 & I (Creutz) & creutz\_ratio\_exact\_perimeter\_cancellation & [propext, Quot.sound] \\
T7 & I (Creutz) & creutz\_ratio\_zero\_in\_perimeter\_law & [propext, Quot.sound] \\
T8 & II (Scalar) & block\_diagonal\_center\_cmi\_decomposition & [propext, Quot.sound] \\
T9 & II (Scalar) & center\_duality\_sign\_flip\_antisymmetry & [propext, Classical.choice, Quot.sound] \\
T10 & II (Scalar) & disjoint\_collar\_torus\_minimum\_Lx\_four & [propext, Quot.sound] \\
T11 & II (Scalar) & cylinder\_open\_x\_no\_backwrap & [propext, Classical.choice, Quot.sound] \\
T12 & II (Scalar) & delta\_reg\_trace\_excess\_on\_nullity & [propext, Quot.sound] \\
T13 & II (Sanity) & strong\_coupling\_inverse\_sigma\_vs\_sqrt\_separation & none (kernel-pure) \\
T14 & II (Sanity) & phase\_asymmetric\_tracking\_sign\_reversal & [propext, Quot.sound] \\
T15 & II (Sanity) & jrsww\_neglogF\_cmi\_envelope\_order & [propext, Classical.choice, Quot.sound] \\
T16 & I (decide) & cert\_torus\_3x2\_gauss\_plaquette\_commutation & [propext] \\
T17 & I (decide) & cert\_torus\_4x2\_gauss\_plaquette\_and\_loops & [propext] \\
T18 & I (decide) & cert\_ladder\_4x1\_exact\_incidence & [propext] \\
 

%

## AST-Audited Pure-Stdlib Zero-Float Certificate (ZERO\_FLOAT\_AST\_CLEAN)

To eliminate floating-point doubt on every foundational claim of the paper,
 scripts/verify_lgt_recoverability_v2.py uses exclusively Python's exact standard-library
fractions.Fraction and int arithmetic with dyadic interval arithmetic ($88$-bit
precision), audited by a self-inspecting AST scanner that certifies ZERO\_FLOAT\_AST\_CLEAN
($0$ float/complex literals, $0$ float() calls, $0$ banned imports such as math,
numpy, scipy, or decimal). Table~ summarizes the four
verification suites, whose deterministic JSON output is sealed by the cryptographic hash

 \_SHA256 = d9edc28307c66b8089f4a18b8b8e30abdb6af76f6451d445cab32e4ef8869fcb.

In Suite~B, exact Sylvester $LDL^ $ inertia counts paired with Temple's lower bound~
certify the $4 1$ open-ladder ground energy and $ > 4$ gap locking at $g \1/2, 1, 2\$
and prove $ _ tun(14, 1/2) = 0.000091552738 < 10^-4$ for v1's $L=14$ TFIM control.
In Suite~C, exact rational Davis--Kahan eigenvector error propagation feeds rigorous dyadic intervals
through the explicit $4 4$ matrix square root $ _BC^1/2$ and the explicit $8 8$
CPTP Petz output $ _ABC$ on the $2 2$ dual torus ($3$ independent plaquette qubits
after quotienting $ _p B_p = +1$), certifying $ ( _8 8) = 1.000000000000$ and
both $ = - F$ and $1 - F$ to $12$ exact decimal digits at $g = 1/3$ (deconfined) and
$g = 2$ (confined) without midpoint collapse. Suite~D executes $24$ adversarial red-team mutations
(corrupted plaquette incidence bits, mutated boundary-field multiplicities, invalid Sylvester
separators, perturbed eigenvectors, scaled Petz matrices, division-by-zero interval straddles, and
inverted order checks) and catches $24/24$.

 
 Zero-float pure-stdlib certificate summary (results/zero\_float\_certificate\_v2.json,
ZERO\_FLOAT\_AST\_CLEAN, ALL\_PASS=True, $24/24$ red-team mutations caught).

 !%

@llll@
 
Suite & Target System & Exact Certified Quantities (12-digit enclosures) & Status \\
 
A & $3 2, 4 2$ Tori \& $4 1$ Ladder & $ $ $[G_v,B_p]=0$, Bianchi/Gauss, loops, $ (H^2)$ at $g= 12,1,2$ & PASS \\
B & $4 1$ Ladder ($g=1/2$) & $E_0 = -9.993116381096$, $ (4.493116, 5.993116)$, $ Syl_E_0=[1,0,15]$, $ Syl_E_1=[5,0,11]$ & PASS \\
B & $4 1$ Ladder ($g=1$) & $E_0 = -13.496041109507$, $ (7.496041, 8.496041)$, $ Syl_E_0=[1,0,15]$, $ Syl_E_1=[5,0,11]$ & PASS \\
B & $4 1$ Ladder ($g=2$) & $E_0 = -26.062469454430$, $ (15.062469, 17.062469)$, $ Syl_E_0=[1,0,15]$, $ Syl_E_1=[5,0,11]$ & PASS \\
B & TFIM Control ($L=14, g=1/2$) & $ _ tun = 0.000091552738 < 10^-4$, $ Syl=[1,0,13]$ & PASS \\
C & $2 2$ Dual Torus ($g=1/3$) & $E_0 = -12.150855673272$, $ (- F)=0.006884630635$, $1-F=0.006860985859$, $ =1$ & PASS \\
C & $2 2$ Dual Torus ($g=2$) & $E_0 = -16.062864752168$, $ (- F)=0.001979720787$, $1-F=0.001977762433$, $ =1$ & PASS \\
D & Adversarial Red-Team Suite & $24/24$ genuine mutations (M01--M24) rejected & PASS \\
 

%

## Scope, Limitations, and Outlook

In keeping with strict epistemic discipline, we highlight four explicit boundaries of our results:

 Abelian discrete gauge group: All exact calculations target $(2+1)$D $ $ LGT;
 extending the Kramers--Wannier center-duality order parameter and confined scaling crossover to
 continuous Abelian $U(1)$ or non-Abelian $SU(N)$ lattice gauge theories—where glueball masses
 $m_G $ dominate the continuum limit while lattice strong-coupling corrections
 again yield logarithmic $ (g)$—remains an important open direction.
 Finite 2D system sizes ($L_x L_y 5 3$ and $4 4$): While
 $32$- and $33$-link exact diagonalization cleanly resolves both gapped phases, the 2+1D Ising
 critical peak, and the confined crossover, precision extraction of the asymptotic critical
 exponent $ 0.630$ requires larger 2D lattices ($L_y 6$) via 2D tensor networks
 (PEPS/DMRG) or quantum Monte Carlo.
 Asymptotic strong-coupling Petz vs.\ CMI: Direct CPTP Petz error $ (w)$ is
 evaluated across $w \1,2,3\$ up to $g = 1.08$ (where $11/11$ points pass JRSWW cleanly above
 the float64 support floor $10^-12$); for $g [1.20, 2.40]$, where $I(w=3)$ drops
 below $10^-12$, our crossover fit tracks exact von Neumann CMI across $w \1,2\$, which
 upper-bounds $ $ via JRSWW.
 Formalization boundary: Lean~4.36.0 verifies all $18$ discrete topological,
 algebraic, and finite $ $ incidence theorems in Table~, while the zero-float
 Python certificate verifies exact rational spectra and explicit $8 8$ CPTP Petz recovery;
 continuum 2+1D Ising hyperscaling and perturbative scaling remain analytical and numerical.

## Reproducibility and Code Availability

All source code, standalone Lean~4.36.0 proofs ( lean/LgtRecoverabilityWilsonV2.lean,
 lean/AuditAxioms.lean), the AST-audited zero-float verifier
( scripts/verify_lgt_recoverability_v2.py), deterministic exact-diagonalization
benchmarks ( scripts/lgt_recoverability_wilson_v2.py), plotting scripts
( scripts/plot_figures_v2.py), BOM-free JSON datasets, and the $6/6$ passing
pytest suite ( tests/test_lgt_recoverability_v2.py) are publicly archived under
the MIT License at
 https://github.com/lluiseriksson/lgt-recoverability-wilson-2d-v2 (release v1.0.0).

99

 Wegner1971
F.~J.~Wegner,
``Duality in generalized Ising models and phase transitions without local order parameters,''
J.\ Math.\ Phys. 12, 2259--2272 (1971).

 Kogut1979
J.~B.~Kogut,
``An introduction to lattice gauge theory and spin systems,''
Rev.\ Mod.\ Phys. 51, 659--713 (1979).

 Creutz1980
M.~Creutz,
``Monte Carlo study of quantized $SU(2)$ gauge theory,''
Phys.\ Rev.\ D 21, 2308--2315 (1980).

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

 Donnelly2012
W.~Donnelly,
``Decomposition of entanglement entropy in lattice gauge theory,''
Phys.\ Rev.\ D 85, 085004 (2012).

 CasiniHuertaRosabal2014
H.~Casini, M.~Huerta, and J.~A.~Rosabal,
``Remarks on entanglement entropy for gauge fields,''
Phys.\ Rev.\ D 89, 085012 (2014).

 Donnelly2014
W.~Donnelly,
``Entanglement entropy and nonabelian gauge symmetry,''
Class.\ Quantum Grav. 31, 214003 (2014).

 Kato1995
T.~Kato,
Perturbation Theory for Linear Operators, 2nd ed.,
Springer, Berlin (1995).

 Bhatia1997
R.~Bhatia,
Matrix Analysis, Graduate Texts in Mathematics, Vol.~169,
Springer, New York (1997).

 BloteDeng2002
H.~W.~J.~Bl\"ote and Y.~Deng,
``Cluster Monte Carlo simulation of the transverse Ising model,''
Phys.\ Rev.\ E 66, 066110 (2002).

 KosPolandSimmonsDuffin2016
F.~Kos, D.~Poland, D.~Simmons-Duffin, and A.~Vichi,
``Precision islands in the Ising and $O(N)$ models,''
JHEP 08, 036 (2016).

 Eriksson2026v1
L.~Eriksson,
``Recoverability Length Scales and Wilson Loops in Lattice Gauge Theories: Protocol, Definitions,
and Conjectural Links to Confinement Diagnostics,''
AIRR Record ARR-2026-4P264G2DC08DTTKP v1 / ai.vixra:2601.0044 (2026).

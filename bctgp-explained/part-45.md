# Branching Cosmic-Time Generative Presentism (BCTGP) — Explained

Part 45 of 70 (1,794 words)

Corollary 13.14 (A regulated spontaneous-collapse network). Fix a finite, causally orderable family

of bounded regions O_k, with smearings h_k supported in O_k, hit probabilities p_k, and widths σ_k.

Let the law specify that at each O_k a collapse event occurs with probability p_k, independently of

the state, and that its center y is drawn by the Born rule with the update of Proposition 13.12. The

resulting single-outcome process is spontaneous in the sense of GRW: its events are prescribed by

the law, not by an experimenter. It has foliation-independent history probabilities, its event

statistics in any set of regions do not depend on operations in causally separated regions,

including in Sorkin’s configuration, and it is generable from the present field state together with

the realized events. By Proposition 13.7, whose Kolmogorov extension holds equally for standard

Borel outcome spaces such as ℝ, the history measure extends to countable past-finite families of

regions.



Proof. Theorem 13.13 with Proposition 13.12, and Proposition 13.7. □



In the two-mode realization of Sorkin’s configuration used in Example 13.10, replacing the

intermediate operation by a Gaussian collapse with σ = 0.6 gives Bob’s probability of reading 1 as

0.3449027185 when a collapse is certain and 0.2541731691 when it occurs with probability 0.4. Both

values agree with the formula ½ − ½ exp(−λ_B²)(1 − p + p exp(−λ_B²/(2σ²))). Neither Alice’s detector

nor her kick changes them by more than 10⁻¹³ (Appendix B, item 18).



Corollary 13.14 is a first construction of spontaneous relativistic events with the properties CTGP

requires, but its limitations are substantial and should be stated plainly.



    (L1) *Fixed regions.* The family of collapse regions is fixed in advance. This is a

    regularization and is not Lorentz-invariant. Section 13.10 lets a covariant Poisson law choose

    the centers, proves what then holds exactly, and identifies the obstructions to a fully

    covariant version.



    (L2) *Linear field observables.* The collapse localizes the value of a smeared field, which is

    linear in φ. Collapse theories that localize matter act on mass density, which is quadratic in

    the fields, and functions of quadratic observables are not Weyl-diagonal in general; Theorem

    13.13 does not apply to them. A mathematically consistent stochastic update need not produce the

    localization that an objective-collapse ontology requires, and whether field-linear collapse can

    play that role is open.



    (L3) *Energy.* As in collapse models generally, the collapses do not conserve the field’s

    energy, because narrowing the distribution of φ(h) broadens that of its conjugate. Proposition

    13.16 gives the exact, state-independent cost of each collapse. Any physical version must

    respect the experimental bounds on such effects (Bassi et al. 2013).



    (L4) *Free fields and fixed background.* Interacting fields, for which commutators of smeared

    fields are not multiples of the identity, and dynamical geometry are not covered.



The construction also illustrates Proposition 13.2 once more. The same random-displacement channel

can be unraveled by unitary kicks, which localize nothing, by the cosine and sine operators of the

gapless detector, which localize φ(f) only modulo π/λ, or by Gaussian collapses, which localize it

around a single value. No-signaling depends only on the channel. Localization depends on the

unravelling, which is the part that a collapse ontology must justify. Proposition 13.15 shows that

the unread channel of a Gaussian collapse is itself a Gaussian mixture of unitary kicks.



Q13.8 The Unread Collapse Channel: Random Kicks and Energy–Momentum Cost

~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~



Conventions for continuous outcomes. From here on, an instrument with outcome space (Ω, 𝔉), a

standard Borel space such as ℝ or ℝⁿ, is a map Δ ↦ I(Δ) from 𝔉 to normal completely positive maps on

trace-class operators, countably additive in trace norm on every state, with I(Ω) trace-preserving.

Its Heisenberg duals I*(Δ) are normal, and the dual N* = I*(Ω) of the unread channel is unital. The

Gaussian collapse of Proposition 13.12 is such an instrument, with Ω = ℝ and I(Δ)(ρ) = ∫_Δ K_y ρ K_y

dy, the integral converging in trace norm. All statements about continuous outcomes below are made

in this sense.



Proposition 13.15 (The unread Gaussian collapse is a random kick). Let A be a self-adjoint operator,

possibly unbounded, σ > 0, and K_y = (2πσ²)^{−1/4} exp(−(A − y)²/(4σ²)) for y ∈ ℝ.



    (a) The operators K_y are bounded, y ↦ K_y is strongly continuous, and ∫ K_y² dy = 1. The

    outcome y is distributed as the Born-rule distribution of A convolved with a centered Gaussian

    of variance σ².



    (b) The unread channel is a Gaussian mixture of unitary kicks generated by A:



        N(ρ) = ∫ K_y ρ K_y dy = ∫ γ(t) e^{−itA} ρ e^{itA} dt,     γ(t) = (2σ²/π)^{1/2} exp(−2σ²t²),



    so the kick parameter t is centered Gaussian with variance 1/(4σ²). In a spectral representation

    of A, N multiplies the kernel ρ(a, a′) by exp(−(a − a′)²/(8σ²)), the characteristic function of

    γ evaluated at a − a′.



Proof. (a) Boundedness and strong continuity follow from the functional calculus. For every vector ψ

with spectral measure μ_ψ of A, ∫ ⟨ψ, K_y² ψ⟩ dy = ∫∫ (2πσ²)^{−1/2} exp(−(a − y)²/(2σ²)) dy dμ_ψ(a)

= ‖ψ‖², and the same integrand, integrated over a only, is the convolution formula for the outcome

density. (b) By the spectral theorem in multiplication form, the Hilbert space is L²(X, ν) with A

acting as multiplication by a real function a. A trace-class ρ is Hilbert–Schmidt, with a kernel

ρ(ξ, ξ′). The kernel of K_y ρ K_y is κ_y(a(ξ)) ρ(ξ, ξ′) κ_y(a(ξ′)), with κ_y(a) = (2πσ²)^{−1/4}

exp(−(a − y)²/(4σ²)); completing the square as in the proof of Proposition 13.12 and integrating

over y gives exp(−(a(ξ) − a(ξ′))²/(8σ²)) ρ(ξ, ξ′). The kernel of e^{−itA} ρ e^{itA} is e^{−it(a(ξ) −

a(ξ′))} ρ(ξ, ξ′), and ∫ γ(t) e^{−itd} dt = exp(−d²/(8σ²)). The two trace-class operators therefore

have the same kernel and coincide. □



The selective instrument and its unread channel must be kept apart. Selectively, a collapse with

outcome y multiplies the spectral amplitude of A by a Gaussian of width σ centered at y and

genuinely narrows the distribution of A. The unread channel is a random-unitary channel, and it has

a second unravelling in which the recorded outcome is the kick parameter t. That record is

independent of the state, and each kick leaves the distribution of A unchanged. The two unravellings

localize differently and have the same channel, which is Proposition 13.2 in its sharpest form. No-

signaling, a property of the channel, can therefore be established in the random-kick picture, while

localization, a property of the unravelling, cannot. For a free field, e^{itφ(h)} W(g) e^{−itφ(h)} =

e^{−itE(h,g)} W(g), so each kick multiplies Weyl operators by phases. This is the mechanism behind

Proposition 13.12, and it is what Theorem 13.17 below abstracts.



Proposition 13.16 (Energy–momentum cost of Gaussian collapse). Let N be the unread channel of

Proposition 13.15.



    (a) *Position collapse of a particle.* Take one degree of freedom with [Q, P] = iħ and a real

    potential V that is locally integrable and bounded below, and let H be the self-adjoint operator

    of the closed quadratic form q(ψ) = ‖Pψ‖²/(2m) + ⟨ψ, Vψ⟩ on the form domain D(P) ∩ D(|V|^{1/2}).

    Call a state ρ = Σ_i p_i |ψ_i⟩⟨ψ_i| of finite energy if every ψ_i lies in the form domain and

    ℰ(ρ) = Σ_i p_i q(ψ_i) is finite. For A = Q, if ρ has finite energy, then so does N(ρ), and



        ℰ(N(ρ)) − ℰ(ρ) = ħ² / (8mσ²),



    independently of ρ and of V. Collapsing all three coordinates of a particle in three dimensions

    costs 3ħ²/(8mσ²).



    (b) *Quadratic systems.* For finitely many canonical degrees of freedom R = (q_1, …, q_n, p_1,

    …, p_n), let H = ½ Rᵀ M R with M real, symmetric, and positive definite, and let A be linear in

    R. Then [A, [A, H]] is a multiple of the identity and, for every state of finite energy in the

    sense of (a),



        ℰ(N(ρ)) − ℰ(ρ) = −(1/(8σ²)) [A, [A, H]].



    (c) *Free fields in 3 + 1 dimensions.* For a free scalar field of mass m ≥ 0 on four-dimensional

    Minkowski space in its Fock representation, with energy–momentum P^μ, a real test function h

    with Eh ≠ 0, and A = φ(h), every state ρ of finite energy, Tr(ρ H) < ∞, satisfies Tr(N(ρ) P^μ) =

    Tr(ρ P^μ) + ΔP^μ(h) for all four generators, where



        ΔP^μ(h) = (1/(4σ²)) ∫ dμ_m(k) k^μ |ĥ(k)|²,     dμ_m(k) = d³k / ((2π)³ 2ω_k),



    with k⁰ = ω_k = (|k|² + m²)^{1/2} and ĥ(k) = ∫ h(x) e^{ik·x} d⁴x. Equivalently, ΔP^μ(h) is the

    conserved energy–momentum of the classical solution Eh, divided by 4σ². It does not depend on

    the state; it is unchanged when h is translated; it transforms as a four-vector, ΔP(h ∘ Λ^{−1})

    = Λ ΔP(h); and it is future-directed and timelike.



    (d) *Curved backgrounds.* Let φ be the minimally coupled free scalar field of mass m ≥ 0 on a

    four-dimensional globally hyperbolic spacetime, ω a Hadamard state, and h a real test function.

    Then the state ω_N = ω ∘ N* after an unread Gaussian collapse of φ(h) is Hadamard, its

    symmetrized two-point function is that of ω plus (Eh ⊗ Eh)/(4σ²), and its renormalized

    stress–energy tensor, defined by Hadamard point-splitting, is



        ⟨T_{μν}⟩_{ωN} = ⟨T_{μν}⟩_ω + T^{cl}_{μν}[Eh] / (4σ²),



    where T^{cl}_{μν}[u] = ∇_{μu} ∇_{νu} − ½ g_{μν} (∇^{αu} ∇_{αu} − m²u²) is the classical

    stress–energy tensor, in signature (+, −, −, −).



Proof. In each case N*(B) = ∫ γ(t) e^{itA} B e^{−itA} dt by Proposition 13.15(b). (a) The unitary

e^{−itQ} preserves the form domain: it commutes with V, and the Weyl relation e^{itQ} P e^{−itQ} = P

− ħt gives P e^{−itQ} = e^{−itQ}(P − ħt) on D(P). Hence q(e^{−itQ}ψ) = q(ψ) − (ħt/m)⟨ψ, Pψ⟩ +

ħ²t²‖ψ‖²/(2m), where ⟨ψ, Pψ⟩ is finite on the form domain. The energy functional ℰ is affine, and,

being a supremum of normal functionals given by spectral truncations of the bounded-below operator

H, it satisfies ℰ(∫ γ(t) ρ_t dt) = ∫ γ(t) ℰ(ρ_t) dt by monotone convergence. Averaging over t, with

γ of mean zero and variance 1/(4σ²), gives the result. (b) The unitary e^{itA} is a Weyl operator of

the canonical system. It preserves the form domain of H and shifts R by t times a constant vector s,

so H becomes H + t L + t² H(s), with L linear in R and H(s) the value of the quadratic form on s.

Averaging gives H(s)/(4σ²), and differentiating twice at t = 0 shows that −[A, [A, H]] = 2H(s). (c)

For real t, e^{itφ(h)} φ(f) e^{−itφ(h)} = φ(f) − t E(h, f), so conjugation by e^{itφ(h)} displaces

the field by the classical solution −t Eh. Under a displacement by a classical solution u of finite

energy, the normal-ordered generators transform as P^μ ↦ P^μ + t L^μ + t² P^μ[u], with L^μ linear in

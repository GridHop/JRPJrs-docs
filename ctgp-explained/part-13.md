# Cosmic-Time Generative Presentism (CTGP) — Explained

Part 13 of 67 (1,800 words)

scope is set by its hypothesis. The present formulation is a big-bang-origin formulation: regular

cosmological time requires a past boundary at finite proper time, and past-eternal, bouncing,

cyclic, and emergent cosmologies lie outside its scope. §6.10.1 extends the construction to

universes with a single uniform bounce; the remaining cases would require a further generalization.

This limitation concerns the continuum representative, not the ontology. Cosmological time is CTGP’s

realization of the primitive generative ordering in the emergent geometric regime (§10.3), not the

ultimate source of that ordering; a generalized construction would replace it while leaving the

ordering itself intact.



6.10.1 Extension Through a Bounce



Cosmological time fails in a bouncing universe without a beginning for a precise reason. (A bounce

whose contracting phase itself began at an earlier singularity still has regular cosmological time,

measured from that singularity.) If the contracting phase extends indefinitely into the past, causal

curves continue through the bounce instead of ending at a past boundary, so τ is infinite everywhere

and both regularity conditions of Theorem 17.4 fail. The construction can nevertheless be extended

when the spacetime supplies a distinguished Cauchy surface to play the role of the initial

singularity.



Definition (Surface-relative time). Let S be a spacelike Cauchy surface. For an event p, let



        τ_S(p) = ± sup { L(γ) : γ a causal curve between S and p },  τ_S = 0 on S,



with the positive sign when p lies to the future of S and the negative sign when it lies to the

past. The sign is fixed by the spacetime’s time orientation, not by an additional convention. On

each side of S, τ_S is cosmological time with S in place of the initial singularity. The one-sided

analogues of the regularity conditions of Theorem 17.4 — τ_S finite, and τ_S → 0 along every causal

curve approaching S — are not additional physical assumptions: in a globally hyperbolic spacetime

they follow from S being a Cauchy surface, since every past-inextendible causal curve on the future

side reaches S and the region between S and any event is compact. The argument of Andersson,

Galloway, and Howard therefore carries over on each side, and the level sets of τ_S are future

(respectively past) Cauchy surfaces (Proposition 17.23).



The settled case. In an exact FLRW universe with a single bounce, the surface at the moment of the

bounce — where the scale factor stops decreasing and begins increasing, ȧ = 0 — has zero mean

curvature, is unique, and is a Cauchy surface. Taking S to be this surface, τ_S is cosmic time

measured from the bounce, and the generative present is well defined through the bounce with no

averaging prescription. The stages before the bounce are simply earlier stages, generated and ceased

like any past stage. Such a universe has no first stage; CTGP’s ontology and its tense semantics

(Definition 17.20) do not require the sequence of past stages to be finite.



Scope. Three limits fix the scope of the extension. First, S is an input rather than an output: the

construction presupposes a distinguished Cauchy surface instead of deriving one from the causal

structure alone, as cosmological time does in the big-bang case. Second, in a non-uniform bounce the

regions of zero mean curvature need not join into a single surface, and whether a unique maximal

Cauchy surface exists is open; the existence and uniqueness theorems for such surfaces assume

conditions — compact Cauchy surfaces, symmetries, or energy conditions — that a bounce typically

violates. Third, a cyclic universe has many surfaces of zero mean curvature, and an emergent

universe with an Einstein-static past has zero mean curvature on every slice, so neither supplies a

distinguished S. These cases remain outside the present continuum representative. As before, the

limitation concerns the representative, not the ontology: replacing τ by τ_S where S exists is a

change of representative, not of the Layer 2 claim.



6.11 Admissible Generation Laws

~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~



The kinematic structure of CTGP — a foliation by the level sets of cosmological time, aligned with

matter in cosmology — rests on established results: the causal-structure theorems of Appendix B, the

cosmological time function, and the observed CMB rest frame. The generation law is the one element

that could in principle carry new physics: the function f that fixes how fast σ advances.



This freedom is narrower than it appears. Any generation law in which f carries spatial matter

dependence gives the generation flow an acceleration away from free fall, a_μ = −D_μ ln √f

(Proposition 11.1). That acceleration destroys alignment with matter and, in the presence of

structure, the timelike character of the foliation; stable soft completions fare no better (§11.3).

Within the local, stable classes analyzed in §11, the viable generation laws are those of the form

f = f(σ), equivalent to a relabeling of cosmological time: the generation rate may vary with cosmic

epoch but not across space. The choice of generation law is therefore not confined to Layer 3: it is

constrained by the Layer 2 requirement that the present be a well-defined future Cauchy surface

aligned with matter.



6.12 Succession of Hypersurfaces

~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~



The ontological dynamic is expressed by the succession relation. In the emergent geometric regime,

this takes the form of successive spacelike hypersurfaces; in the pre-geometric regime, it should be

understood as successive generative stages of the causal ordering:



        Σ_σ → Σ_{σ+Δσ}



Each transition is governed by GR's field equations applied to data on Σ_σ without reference to any

data at σ′ > σ; where Σ_σ has corners, the equations are applied in a smooth foliation covering the

same region, which leaves the development, and therefore which events are co-present, unchanged

(§8). This succession is a real unfolding, not a representational one, and on CTGP it is what the

lived flow of time tracks.



[FIGURE: Figure 3]

  Figure 3. Hypersurface generation: successive level sets Σ_σ → Σ_{σ+Δσ} produced from data on the

  present edge by lawful dynamics. The lapse of the cosmological foliation is constant on each level

  set, so equal steps in σ correspond to equal proper time along the maximizing geodesics; systems

  moving relative to them, including clocks at rest in gravitational wells, accumulate less.



----------------------------------------------------------------------------------------------------

7. General Relativity as Initial-Value Generation

----------------------------------------------------------------------------------------------------



Einstein's equations can be written as a well-posed initial-value problem (under standard

conditions). Given Cauchy data on Σ_σ, the dynamical equations determine a unique development — up

to diffeomorphism — in a neighborhood of Σ_σ, without specifying future boundary data. CTGP

interprets this structure as ontological generation: the next hypersurface is not pre-existing but

is computed from the present one by lawful dynamics.



        G_{μν} = 8πG T_{μν}



The Einstein equation governs the generation of each new slice. On the CTGP reading, this equation

is not a constraint on a pre-existing four-dimensional structure but a production rule: given Σ_σ,

it tells us what Σ_{σ+Δσ} is. The hyperbolic character of the equations — their dependence on

initial data rather than boundary data in the future — supports this reading structurally. In the

terms of §5.1, State A is the Cauchy data on Σ_{σ_A}: the induced 3-metric h_{ij}, the extrinsic

curvature K_{ij}, which, together with the lapse and shift, says how h_{ij} is changing, and the

matter fields together with their rates of change. The field equations, in their ADM form (§8), turn

these data into State B, the Cauchy data on Σ_{σ_B}, and the constraint equations hold on every

slice along the way.



Becoming as primitive. Generation is not an ordinary relation between two coexisting states.

Predecessor and successor are never present together, so there is no stage at which both exist and

one produces the other. State A does not produce State B as one existing thing produces another;

State A turns into State B, and no stage contains both. Generation is the universe as a whole, on

its own, generating its transitioning from State A into State B, physically, gaplessly, lawfully,

and causally, while persisting throughout; the transitioning is what is generated, and it can

involve change but does not have to (§5.4). On CTGP, generation is primitive and tensed: the present

has come to be from what was present. The division of labor is exact. Cosmological time supplies the

ordering and co-presence of stages (§6.1), and the initial-value formulation supplies the lawful

connection between successive stages. Neither supplies becoming itself, which is the posit that CTGP

adds to both.



[FIGURE: Figure 4] Figure 4. Minkowski spacetime diagram with the light cone of an event p and

  simultaneity slices of two inertial frames, illustrating the causal structure (I^+, I^−)

  underlying CTGP’s notion of generation.



----------------------------------------------------------------------------------------------------

8. ADM Decomposition and Hypersurface Dynamics

----------------------------------------------------------------------------------------------------



In ADM form, the spacetime metric is decomposed into lapse N, shift N^i, and the induced 3-metric

h_{ij} on Σ_t. The extrinsic curvature K_{ij} encodes how Σ_t is embedded in the ambient spacetime,

with the standard convention in which its trace K = h^{ij}K_{ij} is negative where the slices

expand:



        g_{μν} → (h_{ij}, N, N^i)



        K_{ij} = −(1/(2N))(∂_t h_{ij} − ∇_i N_j − ∇_j N_i)



The dynamical equations and constraints provide a natural slice-to-slice picture. CTGP maps this to

an ontological claim: Σ_σ is literally produced from Σ_{σ−Δσ} by lawful dynamics, without reference

to a pre-existing future slice. The ADM decomposition presupposes a smooth foliation. The

cosmological foliation is smooth wherever its maximizing geodesics form a single-valued congruence;

where they cross and the level sets acquire corners, the dynamics are computed in a smooth foliation

instead, which always exists in a globally hyperbolic spacetime (Bernal and Sánchez 2003, 2005).

Because the field equations are covariant, the development they determine does not depend on the

slicing used to compute it, so this changes nothing about which events are co-present: the level

sets of τ fix co-presence, and the smooth foliation is a computational device. This concerns

computing the development. The stronger claim that the data on a cornered level set by themselves

determine what comes after it would require an initial-value formulation for nonsmooth

hypersurfaces, which the standard theorems do not supply (Proposition 17.2).



The ADM Hamiltonian and momentum constraints ensure that the generated data on each new Σ_{σ+Δσ} are

consistent with the field equations. These constraints are not boundary conditions from the future

but internal consistency requirements on the present slice, further supporting the generative

interpretation.



----------------------------------------------------------------------------------------------------

9. Action Principle on Generated Domains and Cosmological Foliation

----------------------------------------------------------------------------------------------------



9.1 Action Principle

~~~~~~~~~~~~~~~~~~~~



The action principle for CTGP restricts integration to the generated domain M(σ). Within this action

principle, the kinematic equation governing σ is obtained as an Euler–Lagrange condition rather than

stipulated. The CTGP framework is formulated by requiring the physical generative history to satisfy

the stationary-action condition δS = 0, where the action is taken to be:



        S(σ) = ∫_{M(σ)} √(−g) [ L_{GR} + λ(∇_μσ ∇^μσ + f(σ)) ] d⁴x



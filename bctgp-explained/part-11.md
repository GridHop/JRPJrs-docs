# Branching Cosmic-Time Generative Presentism (BCTGP) — Explained

Part 11 of 74 (1,796 words)

“at-at” theory, on which motion “consists merely in the occupation of different places at different

times” (Russell 1903, §447), so that there is no state of motion at an instant, only positions

distributed over times. On a block universe that reply is complete, since the other times exist and

the body is at its other places at them. Under CTGP it cannot be complete. Earlier stages have

ceased to exist and later ones have not yet been generated, so if motion consisted only in positions

at other times, nothing would be moving now, and nothing would ever have been moving at any present.



CTGP’s answer is contained in its definition of a state (§5.1): a state is a system’s configuration

together with how it is changing at that time. How fast and in which direction a body is moving is

therefore part of its present state, not a summary of where it is at other times; that there are

such states of motion has been defended on independent grounds (Tooley 1988; Bigelow and Pargetter

1989). Physics already treats motion in this way. The state of a classical particle is a point

(x, p) of phase space, in which momentum is an independent variable alongside position, and the laws

relate the two through the generation of later states:



        dx/dt = ∂H/∂p,    dp/dt = −∂H/∂x.



The first equation does not define momentum in terms of positions at other times. It is a law,

connecting the momentum a particle has now with the change of position that generation produces.

Field theories are alike. The state of the electromagnetic field on a stage consists of its electric

and magnetic fields there, which fix, through Maxwell’s equations, how both are changing and in

which direction the field’s energy flows. In general relativity the Cauchy data on Σ_σ include the

extrinsic curvature K_{ij}, the rate of change of the spatial geometry (§8). In each case the

present state fixes both where things are and how they are changing, and the laws generate the next

state from both.



Truths about motion and movement then divide by tense, as truths in general do:



    (i) Motion now. “x is moving” is made true by the present state of x, through its momentum

    relative to a reference frame, which is part of how x is changing now. It requires no stage but

    the present.



    (ii) Movement over a span. “x has moved from A to B” is made true by the present world’s past-

    tensed properties: the world has been such that x was at A at one stage and at B at a later one

    and, since the progression is gapless, such that x was at an intermediate place at every stage

    between them (Proposition 17.39). These are the at-at facts. CTGP accepts every one of them,

    grounded in the present world rather than in existing earlier times.



    (iii) Arrival. “x will reach C” is not yet a fact. It is what the laws generate from the present

    state of x: under deterministic dynamics the present state and the laws fix it, and under

    stochastic laws it can remain open until it is generated (§10.1).



Movement is accordingly a persisting system’s change of place across the gapless progression. The

moving body is wholly present at each stage it occupies (§5.2), at one place at each and moving at

each. It does not jump from place to place between stages, because there is nothing between stages

to jump across: between any two stages there are others, and at each of them the body was somewhere.

Its path is a continuous curve σ ↦ x(σ) whose points are not existing places-at-times but the places

it was at successive presents, laid out together in M(σ) as the formal history of its movement

(§6.1). The speed and direction of motion are relative to a reference frame, as relativity requires,

and no local experiment singles out a state of absolute rest. Motion relative to the cosmological

matter frame is nonetheless a definite fact, and a measurable one: the dipole in the cosmic

microwave background records the Solar System’s motion relative to that frame at about 370 km/s

(§12.4). It has no effect on local physics.



Under Postulate 6, motion and movement are as described here within each branch domain. A system

that is moving on a branching stage continues, in every successor domain, from the same place with

the same momentum, and its movement can differ between domains only within the future light cones of

the events at which the domains first differ (Proposition 17.29).



Light is the limiting case. A light pulse has no rest frame, and no proper time elapses along its

path: setting v = c in the relation dτ_{local} = N√(1 − v²/c²) dσ of §9.4.1 gives dτ_{local} = 0.

That does not make its passage instantaneous. Cosmological time increases along every future-

directed causal curve, light rays included (§6.1), and the pulse existed at every stage between its

emission and its absorption, at a different place at each and moving at each. Appendix E.2.1 follows

the light of SN1987A across the space between the Large Magellanic Cloud and the Earth.



====================================================================================================

PART II. Formal Framework

====================================================================================================



----------------------------------------------------------------------------------------------------

6. Mathematical Framework

----------------------------------------------------------------------------------------------------



The continuum formalism of CTGP employs standard Lorentzian geometry (M, g_{μν}) and standard matter

fields as an effective low-energy description valid in the regime where classical geometry has

emerged (see §10.3). At the fundamental level, CTGP remains agnostic regarding the microscopic

realization of its pre-geometric generative structure. The novelty is not in modifying field

equations but in restricting ontological commitment to the present state while using M(σ) as a

formal representation of generated history.



6.1 The Generated Domain and the Generative Present

~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~



Let Σ_σ denote a spacelike hypersurface in a foliation. The generated domain at stage σ is



        M(σ) = ⋃_{σ′ < σ} Σ_{σ′}



The stages Σ_σ are not chosen freely. In the emergent geometric regime, CTGP identifies them with

the level sets of a geometric invariant, the cosmological time function.



Definition (Generative present). For each event p, let the cosmological time be



        τ(p) = sup { L(γ) : γ a past-directed causal curve starting at p },



where L denotes Lorentzian length. Cosmological time is *regular* if τ(p) < ∞ for every p and τ → 0

along every past-inextendible causal curve. CTGP identifies the generative present with the level

sets Σ_τ = {τ = const}. The continuum generation parameter is σ = F(τ) for any strictly increasing

function F; only the level sets are physical, and the choice of F is a labeling convention

(Appendix A.3.1).



By a theorem of Andersson, Galloway, and Howard (Theorem 17.4), regular cosmological time is a

continuous time function whose level sets are future Cauchy surfaces; τ is locally Lipschitz, and

every event lies on a timelike geodesic from the initial singularity whose length equals τ(p).

Wherever τ is differentiable, −∇^μτ is the future-directed unit tangent of that maximizing geodesic,

so g^{μν}∂_μτ∂_ντ = −1. Three consequences follow. In FLRW with a big-bang singularity, τ is cosmic

time t, and the generative present agrees with the cosmological foliation of §9.3. Where the family

of maximizing geodesics develops caustics, as it does inside collapsed structure, τ loses

differentiability: its level sets acquire corners but remain future Cauchy surfaces, so the present

stays globally well defined through structure formation. At such points the level sets are achronal

topological hypersurfaces rather than smooth spacelike ones; since τ is locally Lipschitz it is

differentiable almost everywhere, and statements that use the unit normal of the foliation hold

wherever it is differentiable. And τ is the maximal single-valued continuation of the unit-norm

solution of g^{μν}∂_μσ∂_νσ = −1: before caustics the two coincide, and afterward the smooth-field

description breaks down while the present defined by τ does not (§11.4).



Future Cauchy, not necessarily Cauchy. The level sets of regular cosmological time are future Cauchy

surfaces (Andersson, Galloway, and Howard 1998, Corollary 2.6): writing S_a = {τ = a}, the future

domain of dependence is D^+(S_a) = {τ ≥ a}, so every past-inextendible causal curve from an event at

or after a level set meets that level set, and nothing outside it can influence what comes after it.

The level sets need not be Cauchy surfaces in the full, two-sided sense. Because τ tends to zero

toward the past along every inextendible causal curve and increases strictly and continuously along

it, such a curve meets a level set exactly once if it reaches larger values of τ, and not at all

otherwise; a nonempty level set is therefore a Cauchy surface exactly when every future-inextendible

causal curve passes beyond it. A worldline that ends at the Cauchy horizon inside a rotating black

hole, whose causal past contains the entire exterior, meets every later level set despite its finite

proper time (§9.4.1). A worldline that ends at a spacelike black-hole singularity, as in the

Schwarzschild interior, instead has bounded τ, so in a universe containing such black holes later

level sets are not met by it and are future Cauchy surfaces without being Cauchy surfaces. This is

the geometric condition that generation requires, and the geometry requires nothing more: a system

whose worldline has ended at a singularity before a given stage is not among what exists at that

stage, and every worldline that continues past a level set crosses it exactly once. The future

Cauchy property is necessary for generative sufficiency but does not by itself establish it. That

the data on a level set actually determine their successors, or fix the probabilities of their

successors, is a further, dynamical matter. It holds for general relativity and for relativistic

field theories with well-posed initial-value formulations, given data of suitable regularity on

smooth spacelike hypersurfaces (§7; Proposition 17.2), and extending it to level sets with corners

would require a generalized formulation not established here; for the fundamental laws, including

any quantum-gravitational completion, it is the generability requirement of §12.2, which CTGP treats

as a refutable commitment rather than as a consequence of the geometry.



CTGP is formulated for globally hyperbolic spacetimes. This restriction follows from the framework's

stated postulates rather than being adopted for convenience, and it matters which postulates deliver

it. Becoming alone excludes closed timelike curves, since no event can be among the conditions of

its own production. It does not by itself exclude every failure of global hyperbolicity. Anti-de

Sitter spacetime contains no closed timelike curves, yet it is not globally hyperbolic, because data

must be supplied at its timelike boundary at every stage. Such spacetimes are excluded by CTGP's

stronger requirement that each stage suffice for its successors, with no input from a boundary, a

naked singularity, or a region beyond a Cauchy horizon. Once the ordering is given by regular

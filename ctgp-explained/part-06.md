# Cosmic-Time Generative Presentism (CTGP) — Explained

Part 06 of 62 (1,799 words)

5.4 Continuous Causal Becoming and Conservation

~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~



CTGP does not interpret temporal succession as a sequence of disconnected states appearing and

disappearing independently. Rather, each present state emerges from immediately preceding states in

unbroken causal continuity. Temporal progression is therefore understood as an uninterrupted process

of physical becoming, in which later states arise from prior states and inherit their consequences

through lawful causal continuity.



Earlier states cease to exist, yet the transition from one state to the next is not a discontinuous

replacement but the gapless temporal and generative progression of physical reality itself.

Accordingly, CTGP views time as an ongoing causal-temporal progression in which reality continuously

becomes what it next is, in accordance with physical law.



Present physical records are instantiated in finite substrates and are therefore constrained by

entropy production, decoherence, noise, and storage limitations. Record formation depends on

amplification and stabilization of correlations; record persistence depends on resistance to

thermodynamic degradation; and record erasure, when it occurs via logically irreversible operations,

incurs a minimum thermodynamic cost as described by Landauer’s principle. CTGP therefore entails

that the universe’s accessible causal archive is finite and continually changing, without implying

that all past truths are stored or that failure of record formation carries a Landauer cost.



CTGP’s conception of continuous causal-temporal progression is consistent with, and clarified by,

the geometric understanding of conservation laws expressed through Noether’s theorem. A natural

question for any presentist framework is what grounds physical continuity if earlier states do not

persist. The structure of modern physics provides part of the answer. Conserved quantities arise

from symmetries of physical law rather than from the persistence of particular physical

configurations: time-translation symmetry yields energy conservation, spatial-translation symmetry

momentum conservation, and rotational symmetry angular-momentum conservation. In general relativity,

however, these global conservation laws hold only where the spacetime possesses the corresponding

symmetries; an expanding universe, for example, conserves no global energy in general. What holds

generally is local conservation, ∇μTμν = 0, and that local lawful continuity is what CTGP requires.

Matter distributions, field configurations, and organizational structures may change, or cease to

exist in their earlier form, while still participating in lawful transformations constrained by

local conservation. On this reading, continuous causal progression within M(σ) is not arbitrary

succession but lawful progression constrained by invariant structures inherited from spacetime and

dynamical symmetries; CTGP does not invoke Noether’s theorem as a proof of its ontology, but as

independent physical support for its continuity claims.



Conservation laws govern physical quantities, not particular arrangements. The continued

conservation of energy, momentum, angular momentum, and other invariant quantities does not imply

persistence of earlier physical organizations; conserved quantities remain embedded within

continuously changing physical processes whose specific configurations change through time. CTGP

therefore interprets conservation as evidence of lawful continuity across temporal and generative

progression rather than as evidence that earlier states remain ontologically present. This refines

item (i) of the conservation/organization/recoverability distinction above: physical existence

continues through temporal and generative progression under symmetry-constrained laws, while what

does not persist is the earlier state itself, whose specific organization (item (iii)) may cease or

may recur in later states. Conservation, continuity, and presentism are accordingly not in tension:

the persistence of causal influence reflects lawful causal continuity governed by conserved

structure, not the continued existence of earlier states.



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

function F; only the level sets are physical, and the choice of F is a labeling convention (Appendix

A.3.1).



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

cosmological time (Postulate 3), global hyperbolicity follows as a theorem (Theorem 17.4). Given

these postulates, CTGP entails that physically realized spacetime is globally hyperbolic, and

classifies Cauchy-horizon and closed-timelike-curve solutions as unrealized idealizations; it does

not claim that global hyperbolicity follows from the bare concept of becoming. The entailment

carries falsifiable content through what it excludes: a confirmed observation of closed timelike

curves, or of any phenomenon requiring a Cauchy-horizon-crossing region to be physically realized,

would refute the framework (§9.4.2; §13). Eternalism, by contrast, permits spacetimes containing

closed timelike curves and laws that allow them. The two views therefore do not make the same claim

about global hyperbolicity, even though both are consistent with the observations to date: CTGP

takes a risk that eternalism does not, which is the same asymmetry that underlies the generability

constraint (§12.2).



Locating the present without the future. Cosmological time is defined on a spacetime (M, g), and the

theorem that its level sets are future Cauchy surfaces concerns the whole manifold. It might

therefore seem that CTGP needs the completed block to say which surface is present. It does not. By

definition, τ(p) is the supremum of the lengths of past-directed causal curves from p, so its value

at p depends only on the causal past J^−(p); the regularity conditions are likewise past-directed.

Whether an event lies on Σ_σ is therefore fixed by its past alone, and no future region enters. What

makes the lengths of those past curves well defined, although the past does not exist, is what

grounds every past truth (§5.2): τ is itself a past-tensed magnitude of the present, fixed by the

present’s having been preceded by causal histories of those lengths. Global statements about the

full manifold belong to the mathematical representation of spacetime as it would be generated; they

show that the construction is well behaved, and they do not ground which slice is present. Nor does

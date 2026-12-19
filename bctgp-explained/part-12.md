# Branching Cosmic-Time Generative Presentism (BCTGP) — Explained

Part 12 of 73 (1,800 words)

claims that cosmological time, defined from the causal and metric structure alone, supplies a

physically distinguished foliation wherever it is regular, and that in our universe this foliation

approximately coincides, on large scales, with the rest frame of the cosmic matter distribution. The

construction does not presuppose the idealized fundamental observers of standard cosmology: the

maximizing geodesics of cosmological time play the role those observers would play, and they are

fixed by the geometry wherever cosmological time is regular, however lumpy the matter distribution.



This encodes CTGP’s generative temporal asymmetry: future hypersurfaces Σ_{σ′>σ} are excluded from

M(σ). Figure 2 illustrates this structure.



[FIGURE: Figure 2]

  Figure 2. The generated domain M(σ). The present edge Σ_σ is the active boundary of generation;

  earlier stages Σ_{σ′} (σ′ < σ) constitute the formal history M(σ), and future stages are not part

  of the domain. Lines are schematic level sets of σ, not independently existing slices.



6.2 Causal-Theoretic Foundation of the Generation Parameter

~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~



CTGP introduces a scalar parameter σ intended to index the growth of the generated spacetime domain

M(σ). A natural concern is that any such parameter appears ad hoc: why should the ordering of

ontological generation be determined by a particular scalar rather than another curvature invariant

or entropy measure? A deeper answer emerges from the causal structure of relativistic spacetime

itself.



The starting point is a result due to Hawking, King, and McCarthy (1976), which suggests that in

suitably well-behaved relativistic spacetimes the chronological relation I^+(p) — the set of events

reachable from p by future-directed timelike curves — determines the conformal structure of the

spacetime metric. Once the chronological ordering is known, the topology and light-cone structure

can be reconstructed uniquely up to an overall conformal factor. Malament (1977) subsequently

strengthened this result by indicating that the causal ordering relation alone suffices to determine

the conformal metric structure under mild conditions. The philosophical significance is direct:

temporal precedence in relativistic spacetime is not a coordinate artifact but is already encoded in

the causal structure itself. CTGP therefore does not introduce σ as an external time parameter

imposed upon GR. Rather, σ is understood as a physically selected refinement of the causal ordering

already implicit in globally hyperbolic spacetime. Most scalars — Ricci scalar, Weyl invariants,

Kretschmann scalar — cannot serve this role because they do not increase monotonically along every

future-directed causal curve and do not define Cauchy foliations; they fail the most basic

requirement of a temporal ordering parameter.



From the causal ordering, a continuous global time function can be constructed via Geroch’s volume-

time method. Let J^−(p) and J^+(p) denote the causal past and future of an event p, and let μ be an

invariant measure on spacetime. Quantities such as t^−(p) = μ(J^−(p)) increase strictly along every

future-directed causal curve in any distinguishing spacetime and, in globally hyperbolic spacetimes,

define a continuous time function (Geroch 1970), yielding a continuous causal ordering parameter.

This establishes that relativistic spacetime already contains the ordering CTGP needs, independently

of any interpretive choice.



However, a continuous causal ordering is not yet sufficient for the dynamics, whose initial-value

formulation is posed on smooth spacelike hypersurfaces. This refinement is provided by the

Bernal–Sánchez theorems. In any globally hyperbolic spacetime (M, g), there exists a smooth temporal

function t whose gradient is everywhere timelike, and whose level sets Σ_t = const are smooth

spacelike Cauchy hypersurfaces, with M ≅ ℝ × Σ globally (Bernal and Sánchez 2003, 2005). The

existence of time functions of this kind is therefore not an additional physical postulate but a

consequence of the causal geometry of globally hyperbolic spacetimes. The logical structure is:

causal ordering exists (HKM, Malament) → a continuous time function exists (Geroch) → a smooth

Cauchy temporal function exists (Bernal–Sánchez) → CTGP selects, within the class of time functions,

the one fixed by cosmological time (§6.3), which is smooth wherever its maximizing geodesics form a

single-valued congruence (§6.6). Where it is not, the two results divide the labor: the level sets

of τ fix which events are co-present, and a smooth Cauchy temporal function of the kind Bernal and

Sánchez guarantee supplies hypersurfaces on which the dynamics can be computed (§8).



In the pre-geometric regime, Σ_σ denotes a generation stage within the causal ordering induced by σ.

Only in the emergent geometric regime does Σ_σ admit representation as a smooth spacelike

hypersurface.



Two further lines of motivation indicate that the cosmological-time foliation is not an arbitrary

representative of this class. First, in FLRW cosmologies the level sets of cosmological time

coincide with the rest frame of the matter flow, along which entropy production supplies a natural

thermodynamic clock. This is a suggestive coincidence in the symmetric case, not a derivation of σ

from entropy production. Second, in a discrete quantum-gravity setting, σ admits a possible

realization within causal-set approaches, where growth dynamics suggest a natural analogue of

spacetime generation (Rideout and Sorkin 2000): one possible interpretation is that σ corresponds,

in an appropriate continuum approximation, to an averaged measure of generated causal structure.

CTGP does not presently provide a rigorous derivation of this correspondence and therefore treats it

as a motivating analogy rather than a proven result. Importantly, causal-set approaches represent

one possible discrete realization of CTGP’s more general continuous generative-flow ontology; CTGP’s

continuum structure is the generation flow ∇_μσ, and discrete models provide compatible but non-

foundational instantiations. These two independent lines of motivation suggest possible deeper

foundations for σ, but neither presently constitutes a derivation of the CTGP formalism.



6.3 The Generation Parameter as Cosmological Time

~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~



The causal-structure results of HKM, Malament, Geroch, and Bernal–Sánchez jointly establish three

facts: that relativistic spacetime possesses an objective causal ordering not reducible to

coordinate choice; that this ordering can be represented by a continuous global time function; and

that in globally hyperbolic spacetimes it can be smoothed into a temporal function whose level sets

are spacelike Cauchy hypersurfaces. Geometry alone determines the existence of admissible temporal

orderings, though not yet their physical interpretation. CTGP resolves that remaining freedom

through cosmological time, which is fixed by the causal and metric structure alone. In FLRW its

level sets are orthogonal to the comoving matter congruence; beyond FLRW the alignment is

approximate (see *Alignment with matter* below). The matter frame is where the present is realized,

not what defines it. These reconstruction results are additionally strengthened by the pre-geometric

ontology of §10.3: since causal structure determines most geometric information up to conformal

factors, CTGP’s commitment to fundamental causal ordering naturally supports the claim that geometry

is emergent from causality rather than prior to it. The HKM and Malament theorems are not merely

mathematical scaffolding for CTGP; under the pre-geometric reading, they become expressions of the

ontological priority of causal ordering over metric structure. The reconstruction direction — from

causal order to geometry, never the reverse — is precisely the direction CTGP’s Causal

Reconstruction Principle requires.



In the emergent regime the continuum generation parameter is σ = F(τ) with F smooth and F′ > 0.

Wherever τ is differentiable, ∇_μσ = F′(τ)∇_μτ, and σ satisfies the norm condition



        ∇_μσ ∇^μσ = −f(σ),  f(σ) ≡ F′(F⁻¹(σ))² > 0.



The canonical choice F = identity gives σ = τ and f = 1: σ is cosmological proper time, as Postulate

3 states. Other choices relabel the stages without changing them. In FLRW, for example,

σ(t) = ∫ρ̄(t′) dt′ labels each stage by the cumulative mean energy density of the background;

because ρ̄ depends only on cosmic time, this is a relabeling, not a new physical structure.



Alignment with matter. In cosmological spacetimes the maximizing geodesics that define τ are the

comoving free-fall worldlines. In FLRW they coincide exactly with the matter congruence, whose four-

velocity u^μ is the timelike eigenvector of T_{μν}, so that ∇_μσ ∝ u_μ. Beyond FLRW, alignment holds

with the free-fall congruence of pressureless matter in single-stream regions at linear order. It is

not claimed for pressure-supported components — the baryon–photon plasma and radiation do not follow

the same geodesics — or within multistream regions of collapsed structure, where τ remains well

defined but the matter flow is not single-valued.



Admissibility of the generation law. The dependence of the generation rate on σ alone is not a

convention. Laws in which the rate responds to local matter density — for instance f = ρ_c², with

ρ_c := T_{μν}u^μu^ν the matter-frame energy density — are dynamically inconsistent with alignment

and, in the presence of structure, with a timelike foliation (§11). A generation rate may vary with

cosmic epoch through F, but not across space at fixed σ.



6.4 Causality as a Fundamental Structural Principle

~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~



A common objection to present-edge ontologies is that quantum mechanics or a future theory of

quantum gravity may ultimately require the abandonment of causality. CTGP regards this conclusion as

interpretive rather than established.



Within CTGP, causality is a structural feature of the generated domain M(σ). Every event contained

within the present possesses a causal past that is likewise contained within M(σ). This follows from

the causal structure of globally hyperbolic spacetimes (Theorem 17.1) and does not depend on whether

the underlying microphysics is deterministic or indeterministic.



Current quantum theory does not require the conclusion that causal ordering is absent. Bell

experiments constrain local hidden-variable theories but do not uniquely determine the metaphysical

status of causality. Multiple interpretations of quantum mechanics remain compatible with

relativistic causal structure and with all presently available observations.



CTGP is therefore fully compatible with standard relativistic quantum field theory in its

experimentally tested domain. At the quantum-gravity level, approaches that treat causal order as

primitive, such as causal set theory, are natural companions (§15.2); CTGP’s smooth σ-field may be

read as the continuum description of a deeper causal ordering whose directionality is preserved even

where continuum spacetime ceases to apply.



CTGP also distinguishes between causal continuity and deterministic predictability. A process may be

fundamentally stochastic while still occurring within a lawful causal framework. The absence of a

known determining cause for a particular outcome does not imply the absence of prerequisite physical

structures, lawful constraints, or causal continuity with prior generated states. CTGP does not

require strict determinism; it requires only that present reality emerges from prior generated

reality through lawful physical processes, and that no confirmed observation presently requires the

existence of causal influence entirely disconnected from the dynamics of physical states.



CTGP distinguishes between uncaused outcomes and unconditioned existence. An event may lack a prior

determining cause while still requiring a pre-existing physical framework, lawful constraints, and

generated domain within which the event occurs. No confirmed observation presently requires the

existence of events that occur independently of all prerequisite physical structure.



Retrocausality is a speculative interpretive option rather than a settled feature of quantum

physics, and it would conflict with CTGP’s postulate that the future is ontologically absent; CTGP

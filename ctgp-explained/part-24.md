# Cosmic-Time Generative Presentism (CTGP) — Explained

Part 24 of 64 (1,799 words)

causal-set counting as the preferred candidate discrete realization. CTGP is therefore fundamental

at the ordering level, not necessarily at the smooth-manifold level: the smooth σ-field is emergent

in the classical regime, and singular classical regions mark breakdown of the continuum

representation rather than breakdown of temporal ordering itself. This avoids a false dichotomy

between “σ is fundamental as a smooth field everywhere” and “CTGP fails wherever classical GR

fails.” □



Proposition 17.19 (Bridge-Model Identifiability Conditions). Let q = Θ F(X) represent a candidate

mapping from physiological state vector X to phenomenological proxy q. The mapping is empirically

meaningful for CTGP’s psychophysical research program only if: (1) it generalizes to held-out

subjects not used in fitting; (2) it remains predictive after nuisance regression controlling for

arousal, task difficulty, medication status, and global signal; (3) it retains predictive power

under causal perturbation (TMS, anesthesia, sleep-stage shifts, focal lesions); (4) nested model

comparison suggests CTGP-style substrate-sensitive models outperform purely functional baselines;

(5) a primary endpoint is pre-registered. These criteria convert the mapping problem from an

unfalsifiable metaphysical claim into a testable research program. Note that identifiability in this

strong sense is required for the psychophysical extension of Appendix D but is not a prerequisite

for the core spacetime ontology of the main text, which stands on its own physics and philosophy-of-

physics merits. □



Definition 17.20 (Tense Semantics). Let W_σ denote the present world at stage σ, and for σ′ < σ let

Had(σ′, φ) denote the primitive property *having been, at stage σ′, such that φ* (§5.2.1), where φ

ranges over non-tensed propositions.



    (a) *Truth condition.* “At σ′ it was the case that φ” is true at σ iff W_σ instantiates Had(σ′,

    φ).



    (b) *Accuracy condition.* For every σ′ < σ, W_σ instantiates Had(σ′, φ) iff W_{σ′} ⊨ φ.



    (c) *Representation.* M(σ) = ⋃_{σ′<σ} Σ_{σ′} is the formal representation of the history carried

    by the present world’s past-tensed profile. For each σ′ < σ, the represented stage Σ_{σ′}

    satisfies φ in M(σ) exactly when W_σ instantiates Had(σ′, φ).



    (d) *Asymmetry.* W_σ instantiates no property grounded in a future stage, since no stage Σ_{σ″}

    with σ″ > σ exists.



Corollary 17.21 (Nesting). For σ < σ″, M(σ) ⊂ M(σ″).



Proof. Every stage in ⋃_{σ′<σ} Σ_{σ′} also lies in ⋃_{σ′<σ″} Σ_{σ′}. Nesting is a property of the

formal representation; it does not imply that earlier stages continue to exist. □



Proposition 17.22 (No Revision of the Past). For σ < σ″ and every σ′ < σ, Σ_{σ′} satisfies φ in M(σ)

iff Σ_{σ′} satisfies φ in M(σ″).



Proof. By (c) and (b), Σ_{σ′} satisfies φ in M(σ) iff W_σ instantiates Had(σ′, φ) iff W_{σ′} ⊨ φ.

The same chain holds with σ″ in place of σ. □



Proposition 17.22 is the formal counterpart of the claim in §5.2.1 that losing a record does not

change what happened. Records can degrade between σ and σ″; the represented history of every earlier

stage cannot. Together with the accuracy condition of Definition 17.20(b), Proposition 17.22 is the

formal content of the statement in §5.2.1 that the present universe’s Lucretian profile has

accumulated without loss and covers every detail of its past: condition (b) makes the profile

complete and correct at each stage, and Proposition 17.22 keeps what it represents about every

earlier stage unchanged as generation proceeds.



Proposition 17.23 (Surface-Relative Cosmological Time). Let (M, g) be globally hyperbolic and S a

spacelike Cauchy surface, and let τ_S be the signed Lorentzian distance from S (§6.10.1). Then on

each side of S, τ_S is the cosmological time of that region with S as its past (respectively future)

boundary; it is finite, tends to zero on approach to S, and its level sets are future (respectively

past) Cauchy surfaces. Consequently σ = F(τ_S), with F strictly increasing, is an admissible

generation parameter through S. In an exact FLRW universe with a single bounce, taking S to be the

surface of zero mean curvature at the bounce makes τ_S cosmic time measured from the bounce.



Proof sketch. Restrict to the open region I⁺(S), itself globally hyperbolic. Every past-inextendible

causal curve in it approaches S, and J⁻(p) ∩ J⁺(S) is compact for each p, so the supremum defining

τ_S(p) is finite and τ_S → 0 along curves approaching S: the cosmological time of I⁺(S) is regular.

Theorem 17.4 then applies to that region, and the same argument with time reversed applies to I⁻(S).

□



====================================================================================================

PARTS V–X. Quantum Reference Frames and Single-Outcome Dynamics

====================================================================================================



----------------------------------------------------------------------------------------------------

Overview of Parts V–X

----------------------------------------------------------------------------------------------------



Quantum reference frames (QRFs) permit different quantum systems to serve as reference frames,

raising a foundational question for single-outcome theories: how can frame-dependent descriptions

represent one objectively realized history? Cosmic-Time Generative Presentism (CTGP) holds that only

the present exists, that physical reality is generated through successive stages, and that truths

about the determinate past are grounded in primitive past-tensed properties of the present world. We

develop a mathematical compatibility framework connecting these commitments to QRF covariance,

stochastic quantum instruments, and relativistic measurement theory.



We first construct an explicit QRF-covariant, single-outcome quantum model using relational GRW-type

events and a Lucretian truth profile. We establish a frame-independent determinacy criterion,

characterize when different frame descriptions identify the same complete physical state and

realized history, and prove covariance of the generative law and its history probabilities. We

distinguish physical-state identity, historical identity, and observational indistinguishability,

and show that the present quantum state need not determine the complete past. The construction

demonstrates the joint mathematical consistency of these commitments without deriving their

ontological interpretation or establishing physical adequacy.



We then formulate a compatibility program for relativistic quantum field theory, quantum clocks, and

quantum gravity. For specified causally local instruments, we establish conditions for foliation-

independent outcome histories and operational no-signaling. Free-field detector and Gaussian-

collapse constructions identify both sufficient conditions for causal admissibility and obstructions

to extending them to arbitrary local operations and to covariantly located collapses. We calculate

the energy–momentum cost of Gaussian collapse and examine, without adopting it, a cosmological-time-

guided candidate that defines normalized finite-volume dynamics but introduces preferred-frame

structure.



To distinguish formal collapse prescriptions from physical implementations, we compare center-time

ordering, completion-time ordering, and a local field–pointer coupling. The pointer construction

yields foliation-independent statistics, reproduces ordered-collapse predictions for causally

orderable configurations with suitably prepared pointers, and defines a consistent law of outcome

records even in spatially infinite universes. Interfering collapse regions, however, produce

different joint outcome laws, showing that this local coupling does not in general reproduce a

prescribed collapse ordering. Definite pointer readings require an explicit single-outcome

postulate, and infinite-volume generation of the physical state remains open. We also give clock-

neutral descriptions of late-record instruments for two ideal clocks and exhibit interference

between alternative clock-dependent interaction orders.



These results establish a concrete mathematical compatibility framework, not a completed

relativistic theory or an empirical confirmation of CTGP. They separate frame-dependent descriptions

from the identity of realized events, identify which features of single-outcome dynamics survive

changes of reference frame and foliation, and isolate the additional physical requirements for

relativistic collapse, temporal quantum reference frames, and quantum gravity.



Parts V–X develop the quantum reference frame formalism and the single-outcome dynamics on which

CTGP’s quantum commitments rest. Within Parts V–X, unprefixed section, result, equation, table, and

appendix numbers refer to Parts V–X, and references to Parts I–IV are marked as such.



Three layers of claim run through this preprint and should be kept distinct. Layer 1 is established

mathematics adopted without modification: the perspective-neutral framework for quantum reference

frames with a finite symmetry group, quantum instruments (Kraus operators) for stochastic single-

outcome dynamics, and piecewise-deterministic quantum jump processes in continuous time. Layer 2

consists of the definitions proposed here: the complete ontological state, the space of admissible

histories, the determinacy criterion, the cross-frame identification criterion, and the validity

condition for frame-relative laws. Layer 3 is the concrete model of Part VII, which shows that the

Layer 2 definitions are jointly satisfiable by an explicit dynamics. Part IX adds a further kind of

material, a research program, whose items are labeled by status: proved theorems and propositions,

definitions offered as proposals, and conjectures or targets that remain open.



Three kinds of result should likewise be kept apart. An existence result says that at least one

model in a specified class satisfies a given set of commitments. A general compatibility result

would say that every physically admissible QRF theory can accommodate those commitments. A physical

adequacy result would say that the model reproduces the relevant features of established quantum

physics and relativity. This preprint establishes an existence result. It does not establish the

other two, and §17 states precisely why not.



Interpretation enters at identifiable points, and those points are flagged in the text. The theorems

are mathematical consequences of the definitions. The claims that the perspective-neutral state and

the truth profile represent what exists, and that each orbit of frame descriptions represents one

realized present with one history, are interpretive theses (Ontological Reading 4.3 and Thesis

5.10). They are what CTGP adds to the mathematics, and they are argued for rather than derived. The

spaces of histories and the probability measures over future trajectories used throughout are

mathematical representations of possibilities; they do not assert that past or future stages exist

(§4.5).



Part V (§§1–2) states the problem and the background. Part VI (§§3–5) develops the general formalism

for any finite symmetry group. Part VII (§§6–10) builds the concrete model in discrete-stage and

continuous-time form and checks CTGP’s further requirements. Part VIII (§11) identifies what CTGP

adds beyond QRF covariance. Part IX (§§12–16) sets out the compatibility program for relativistic

quantum field theory, temporal quantum reference frames, and quantum gravity. Part X (§§17–19)

states the scope of the results and the open problems, and maps the results back to the original

questions. Appendix A collects the frame-relative forms used in the model. Appendix B contains the

verification script for the model and the finite theorems, with its output and the information

needed to reproduce it, and Appendix C contains separate scripts for the results of §§13.8–13.11 and

§14.5.



Parts V–X add no postulates to those of Parts I–IV, and nothing here is an empirical result. The aim

is to replace schematic statements about CTGP and quantum theory with definitions precise enough to

be proved or refuted.



====================================================================================================

PART V. The Problem

====================================================================================================



----------------------------------------------------------------------------------------------------

Q1. Introduction

----------------------------------------------------------------------------------------------------



CTGP claims that the present stage of the universe is all that exists, that it is generated from the

preceding stage by physical law, and that truths about the past are grounded Lucretian-style in the

present world’s primitive past-tensed properties: the present world has the property *having been,

at stage σ′, such that φ* (Parts I–IV, §5.2.1 and Definition 17.20). Because it entails a unique

factual past, CTGP requires single-outcome realism in quantum theory, which excludes the standard

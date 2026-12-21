# Branching Cosmic-Time Generative Presentism (BCTGP) — Explained

Part 33 of 74 (1,800 words)

Consequently no process occurring at σ_c adds or removes any past-tensed property of the present

world concerning a stage σ′ < σ_c. In particular, if a process at σ_c produces a system y that did

not exist at σ′, then W_σ instantiates no property Had(σ′, φ) with φ attributing to y a condition at

σ′, however exactly the configuration of y matches that of a system x that did exist at σ′.



Proof. The displayed equivalence is Definition 17.20(b). Its right-hand side concerns only the world

at σ′ and makes no reference to any later stage, so nothing occurring at σ_c > σ′ bears on it. If y

did not exist at σ′, then W_{σ′} ⊨ φ fails for every φ attributing to y a condition at σ′, since

nothing at σ′ is y; hence Had(σ′, φ) is not instantiated. □



Proposition 17.39 (Motion at a stage and movement over a span). Let a system x persist through every

stage of [σ_A, σ_B], with σ_B < σ, and let x(σ′) denote its position at stage σ′ relative to a given

reference frame. (i) If x exists at σ, whether it is in motion at σ is fixed by its state at σ,

through its momentum p(σ) relative to the frame, which belongs to that state (§5.1); no stage other

than σ enters. (ii) For x(σ_A) ≠ x(σ_B), “x moved from x(σ_A) to x(σ_B)” is true at σ iff W_σ

instantiates both Had(σ_A, x is at x(σ_A)) and Had(σ_B, x is at x(σ_B)). (iii) Under dynamics with

continuous solutions (§§7–8), σ′ ↦ x(σ′) is continuous on [σ_A, σ_B], and for every σ′ in that

interval



        W_σ instantiates Had(σ′, x is at x(σ′)).



The movement therefore passed through a place at every intermediate stage and omitted none.



Proof. (i) is the definition of a state (§5.1) applied to x. (ii) and (iii) follow from Definition

17.20(a)–(b), applied to the propositions “x is at P”, since x was at x(σ′) at each σ′ ∈ [σ_A, σ_B];

the continuity of σ′ ↦ x(σ′) is the continuity in time of solutions of the field equations and

equations of motion (§7). □



====================================================================================================

PARTS V–X. Quantum Reference Frames and Single-Outcome Dynamics in Each Branch Domain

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



Every definition and theorem in Parts V–X concerns a single branch domain and holds for each.

Postulate 6 enters at one place, the generative law (§4.1), where the alternatives that the

instrument admits at a transition are generated as branch domains. Commitments (C-a) and (C-d),

Thesis 5.10, and every statement of a single outcome or a single realized history are stated per

domain, and the open future and the absence of relative facts hold across branch domains

(§§10.3–10.4). Within Parts V–X, unprefixed section, result, equation, table, and appendix numbers

refer to Parts V–X, and references to Parts I–IV are marked as such.



Three layers of claim run through this preprint, each built on the one before it. Layer 1 is

established mathematics, adopted in full and without modification: the perspective-neutral framework

for quantum reference frames with a finite symmetry group, quantum instruments (Kraus operators) for

stochastic single-outcome dynamics, and piecewise-deterministic quantum jump processes in continuous

time. Layer 2 consists of the definitions proposed here: the complete ontological state, the space

of admissible histories, the determinacy criterion, the cross-frame identification criterion, and

the validity condition for frame-relative laws. Layer 3 is the concrete model of Part VII, which

shows that the Layer 2 definitions are jointly satisfiable by an explicit dynamics. Part IX adds a

further kind of material, a research program, whose items are labeled by status: proved theorems and

propositions, definitions offered as proposals, and conjectures or targets that remain open.



Three kinds of result should likewise be kept apart. An existence result says that at least one

model in a specified class satisfies a given set of commitments. A general compatibility result

would say that every physically admissible QRF theory can accommodate those commitments. A physical

adequacy result would say that the model reproduces the relevant features of established quantum

physics and relativity. This preprint establishes an existence result. It does not establish the

other two, and §17 states precisely why not.



Interpretation enters at identifiable points, and those points are flagged in the text. The theorems

are mathematical consequences of the definitions. The claims that the perspective-neutral state and

the truth profile represent what exists, and that each orbit of frame descriptions represents one

realized present with one history in its branch domain, are interpretive theses (Ontological Reading

4.3 and Thesis 5.10). They are what CTGP adds to the mathematics, and they are argued for rather

than derived. The spaces of histories and the probability measures over future trajectories used

throughout are mathematical representations of possibilities; they do not assert that past or future

stages exist (§4.5).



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



Parts V–X add no postulates, Postulate 6 enters only through the generative law (§4.1), and nothing

here is an empirical result. The aim is to replace schematic statements about CTGP and quantum

theory with definitions precise enough to be proved or refuted.



====================================================================================================

PART V. The Problem

====================================================================================================



----------------------------------------------------------------------------------------------------

Q1. Introduction

----------------------------------------------------------------------------------------------------



CTGP claims that the present is all that exists—the present stages of all branch domains at one

value of cosmological time (Parts I–IV, §5.5)—that each stage is generated from its preceding stage

by physical law, and that truths about the past are grounded Lucretian-style in the present world’s

primitive past-tensed properties: the present world has the property *having been, at stage σ′, such

that φ* (Parts I–IV, §5.2.1 and Definition 17.20). Because it entails a unique factual past within

each branch domain, CTGP requires single-outcome realism in quantum theory, which excludes the

standard Everettian ontology, and it rejects relational interpretations on which facts are relative

to observers (Parts I–IV, §10.1).



Quantum reference frames put pressure on this combination. In the QRF literature (Giacomini, Castro-

Ruiz & Brukner 2019; Vanrietvelde, Höhn, Giacomini & Castro-Ruiz 2020; de la Hamette & Galley 2020),

there is no external classical reference frame: a physical system is described relative to another

quantum system. A system in a definite position relative to one frame can be in a superposition, and

entangled, relative to another. Three questions then arise for CTGP. Is determinacy frame-relative?

If two frames describe the present differently, what makes them descriptions of one present and one

history? And where do the Lucretian past-tensed properties sit relative to a quantum state that has

many frame-relative descriptions?



A prior analysis of these questions proposed the schematic representation



        Ω_σ = (S_σ, L_σ),   S_{σ′} ∼ K(S_{σ′} | S_σ),   L_{σ′} = L_σ ∪ ΔL_{σ→σ′},



in which S_σ is the present physical state governing successor-state generation, L_σ is the present

world’s Lucretian past-tensed truth profile, K is a stochastic generative law, and ΔL_{σ→σ′}

represents the truths newly acquired about what occurred during the transition. It drew a key

distinction: CTGP’s unique factual history in each branch domain must be grounded in the chosen

single-outcome quantum ontology, and L represents truths about the history actually generated rather

than serving as an independent mechanism that determines which history occurs. It identified four

tasks:



    (T1) Which propositions are determinate under the chosen quantum ontology.



    (T2) How corresponding physical facts are identified across quantum reference frames.



    (T3) Whether valid QRF transformations preserve the truth of those corresponding propositions.



    (T4) How Lucretian past-tensed properties relate to the physical quantum state without

    introducing unjustified dynamical assumptions.



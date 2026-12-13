# Cosmic-Time Generative Presentism (CTGP) — Explained

Part 24 of 63 (1,799 words)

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

Everettian ontology, and it rejects relational interpretations on which facts are relative to

observers (Parts I–IV, §10.1).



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

distinction: CTGP’s unique factual history must be grounded in the chosen single-outcome quantum

ontology, and L represents truths about the history actually generated rather than serving as an

independent mechanism that determines which history occurs. It identified four tasks:



    (T1) Which propositions are determinate under the chosen quantum ontology.



    (T2) How corresponding physical facts are identified across quantum reference frames.



    (T3) Whether valid QRF transformations preserve the truth of those corresponding propositions.



    (T4) How Lucretian past-tensed properties relate to the physical quantum state without

    introducing unjustified dynamical assumptions.



It added a fifth requirement: a QRF-compatible single-outcome model must also satisfy CTGP’s

requirements of definite generative ordering and generability (T5). It also posed the question at

the heart of T2: how can one establish that two frame descriptions refer to the same realized

history, rather than simply assuming that they do?



This preprint addresses all five tasks by construction. It specifies a class of QRF-covariant,

single-outcome stochastic quantum dynamics, shows that every member of the class admits a CTGP

interpretation, and proves what that interpretation implies. The strategy has three parts. First,

the underlying present state lives in the perspective-neutral (gauge-invariant) Hilbert space of the

QRF framework, and frame descriptions are obtained from it by unitary reduction maps. Second, the

single-outcome dynamics is a stochastic quantum instrument whose operators are invariant under the

symmetry group, so that each outcome is a frame-independent event; this is a relational version of

the flash ontology of the Ghirardi–Rimini–Weber (GRW) collapse model (Ghirardi, Rimini & Weber 1986;

Bell 1987; Tumulka 2006). Third, the truth profile L is defined as the past-tensing of the realized

states and events, so that it is generated by the dynamics rather than feeding into it, and the

space of admissible profiles is specified exactly.



Two clarifications fix the status of the results. First, QRF covariance is not discovered here;

within the perspective-neutral framework it is automatic for any law defined on physical states

(Remark 3.9). What is shown is that a CTGP interpretation can be placed on such dynamics

consistently, and what follows when it is. Second, the question whether CTGP contributes anything

beyond “a QRF-covariant single-outcome model with an attached historical truth profile” has a

definite answer, given in §11: CTGP’s generability, single-outcome, frame-invariant determinacy, no-

revision, and definite-ordering requirements each exclude models that are QRF-covariant, and, within

the perspective-neutral construction, the requirement that every realized event carry physical

states to physical states makes the collapse operators act as relational operators.



In brief, the answers are as follows. Determinacy is not frame-relative (§5.1). Two frame

descriptions describe the same present and the same history exactly when they belong to one orbit of

frame descriptions of a single complete state, which is equivalent to an explicit criterion on

stage, state, and truth profile (§5.2). Matching states is not sufficient, because a present state

does not fix its past; what settles identity of history is the truth profile (§5.2, §5.5). Valid

frame changes intertwine the generative law, so the probability measure over histories, the

conditional independence of the future from the past, and the truth of every determinate proposition

are the same in every frame (§5.3–5.4). And L sits beside the quantum state without driving it: it

is not a function of the present state, the law never takes it as input, and given the law it is

accurate to the state it accompanies (§4.6, §5.6). Part VII shows that an explicit dynamics, in

discrete-stage and continuous-time form, has all of these properties.



Part IX looks beyond the finite model. Relativistic quantum field theory, temporal quantum reference

frames, and quantum gravity each put CTGP’s commitments under new pressure, and none of them can be

settled by the constructions of Parts VI–VIII. Part IX therefore turns the commitments into an

admissibility criterion and proves what can be proved now. In finite form, this includes a realized-

history consistency theorem under which, in causally local finite models, the choice of generative

foliation is empirically invisible. In relativistic form, it includes networks of gapless detectors

on a free field with operational no-signaling in Sorkin’s configuration, a regulated spontaneous-

collapse network built from Gaussian collapses of smeared fields together with the exact energy cost

of such collapses, a no-signaling criterion that does not depend on free fields, and collapses at

Poisson-distributed locations, conditionally on causally orderable configurations, together with the

obstructions to a fully covariant version and a candidate completion using cosmological time that is

developed but not adopted. For quantum clocks, it includes a construction with two ideal clocks in

which the interventions are part of the constraint. Part IX also states the remaining obligations

and possible obstructions precisely, so that each direction can be pursued as a sequence of

mathematical results.



----------------------------------------------------------------------------------------------------

Q2. Background

----------------------------------------------------------------------------------------------------



Q2.1 Quantum Reference Frames and the Perspective-Neutral Framework

~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~



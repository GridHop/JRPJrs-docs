# Cosmic-Time Generative Presentism (CTGP) — Explained

Part 02 of 67 (1,788 words)

formulation of general relativity, global hyperbolicity where applicable, cosmological proper time,

relativistic causal structure, conservation laws, and the observed matter-frame and CMB structure.

Layer 2 is CTGP’s ontological interpretation of that physics, which is the framework’s distinctive

philosophical claim: only the current generative state exists; each earlier state existed when it

was present and does not persist, though its causal consequences persist within the present state;

and the future is genuinely ungenerated. Layer 3 comprises physical hypotheses about how the

generation parameter is realized in the continuum: the form of the generation law, any coupling it

has to matter, and any observable consequences. Layer 1 is not at issue. Layer 2 is argued on

grounds of explanatory economy and carries one structural empirical commitment, that physical law be

generable from the present. Layer 3 is where physical hypotheses can fail, and §11 shows that one

natural family of them does. An objection to a Layer 3 hypothesis leaves Layers 1 and 2 untouched,

and an objection to the ontological reading of Layer 2 leaves the established physics of Layer 1

untouched.



The preprint is organized in ten parts. Part I (Interpretive Framework, §§1–5) sets out the

philosophical case: the motivation, the position of CTGP among presentism, eternalism, and the

growing block, the phenomenological constraint, the comparison with block-universe and growing-block

models, and the five core postulates, together with what they imply for past-tensed properties,

which cannot be copied, and for motion and movement. Part II (Formal Framework, §§6–10) develops the

mathematics: the generative present as the level sets of cosmological time, the generation parameter

and its admissible forms, general relativity as initial-value generation, the ADM decomposition, the

action principle and cosmological foliation, and compatibility with quantum theory and with a pre-

geometric ontology. Part III (Physical Realization and Empirical Standing, §§11–12) determines which

generation laws are dynamically admissible and states precisely what observation can and cannot

establish about the ontology. Part IV (Evaluation, §§13–17) addresses objections, treats

cosmological observables as causal records, situates CTGP relative to causal set theory and growing-

block models, and collects the formal results. Parts V–X (§§Q1–Q19) develop quantum reference frames

and single-outcome dynamics for the framework: the problem (Part V), the general formalism

(Part VI), a concrete model (Part VII), what CTGP adds beyond QRF covariance (Part VIII), a

compatibility program for relativistic quantum fields, quantum clocks, and quantum gravity

(Part IX), and the scope of the results and open problems (Part X). Appendices A–E contain ADM

derivations, causal-structure theorems, a vulnerability assessment, the extension of CTGP to

conscious experience, and a worked example (Supernova 1987A); Appendices QA–QC contain frame-

relative forms and verification scripts for Parts V–X.



Numbering convention. Section, result, equation, table, and appendix numbers in Parts V–X carry the

prefix Q in headings, captions, and references to them from elsewhere, for example §Q4.1 or

Proposition Q13.16. Within Parts V–X the prefix is omitted, so that an unprefixed number there

refers to Parts V–X, and references from Parts V–X to Parts I–IV are marked “Parts I–IV.”



Readers primarily interested in the physics case may proceed directly to §6, §9, §11, and §12, and

readers interested in the quantum framework may begin with the overview of Parts V–X. The discussion

of conscious experience is confined to Appendix D and is not presupposed by any argument in the main

text.



====================================================================================================

PART I. Interpretive Framework

====================================================================================================



----------------------------------------------------------------------------------------------------

1. Introduction

----------------------------------------------------------------------------------------------------



CTGP begins from two distinct sources of friction. The first is the well-known tension between (i)

the mathematical convenience of four-dimensional spacetime descriptions and (ii) the phenomenology

of temporal passage and the asymmetry between past and future. The second, and less often

foregrounded, is the explanatory gap between block universe ontology and the very existence of

dynamic experience: if the universe is simply a completed four-dimensional structure, it is unclear

how or why any part of that structure would constitute or generate the felt succession of 'nows'

that characterizes conscious experience.



CTGP’s core claim is not that relativity is false, but that the ontology suggested by a static

‘block’ is not forced by the formalism. GR’s initial-value structure is entirely compatible with a

generative reading: its dynamical equations are not merely descriptive of a pre-existing block, but

lawlike rules governing a continuously advancing generative flow, whose state at any moment admits

hypersurface descriptions in the emergent-geometric limit. More precisely, minimal generative laws

govern the continuous propagation of the present boundary Σ_σ along the generation flow vector n^μ,

while effective low-energy laws (GR, QFT) govern the detailed dynamics realized upon generated

hypersurfaces.



References to the “σ field” denote the effective continuum representation of the primitive

generative ordering parameter σ (§10.4).



The generative reading of general relativity advanced here is not known to conflict with tested

quantum physics, and it is compatible with several, though not necessarily all, current approaches

to quantum gravity. Relativistic quantum field theory preserves relativistic causal structure at all

experimentally tested scales, while decoherence explains the emergence of classical behavior without

requiring fundamental retrocausality or the abandonment of causal ordering. Several interpretations

of quantum mechanics remain compatible with a causally ordered ontology (§10.1), although CTGP’s

single-outcome requirement excludes standard Everettian ontology, and among quantum-gravity

approaches, causal set theory is a natural companion (§15.2).



CTGP articulates this reading precisely and suggests that it satisfies all local relativistic

constraints while sustaining an open-future ontology.



The framework therefore pursues three interlocking goals: (a) preserving local relativistic

constraints, (b) articulating a global ontology in which only the present physical state exists,

while causal consequences of prior states persist as transformed matter-energy configurations,

inherited structure, and causal records within the present state — without implying that such

records exhaust all truths about the past, and without implying that physical existence vanishes

except for surviving traces, since CTGP locates non-persistence specifically at the level of the

earlier state’s organization rather than at the level of physical continuity itself — and the future

remains ungenerated, and (c) grounding the phenomenology of temporal experience — including

conscious qualia — in the generative structure of the present hypersurface. These goals are

addressed in order: the philosophical case first, the mathematics second, and the implications for

mind and experience third.



CTGP constrains where and when outcomes become ontologically definite — at the advancing present

boundary — without requiring a further selector beyond lawful physical dynamics; conscious agency,

where present, contributes as an emergent causal process within those dynamics rather than as an

extra-physical source of outcome selection.



CTGP introduces no modification to Einstein’s equations and is empirically equivalent to GR at the

level of local dynamics. A note on CTGP’s fundamental ontological character: CTGP is a fundamentally

continuous framework. Its core mathematical structures — the timelike gradient ∇_μσ, the generation

flow vector n^μ, smooth scalar-field representations, continuous propagation equations, a foliation

by future Cauchy surfaces that is smooth wherever the maximizing geodesics of cosmological time form

a single-valued congruence, and the ADM dynamics — are all continuously defined. Continuity here

refers to the generative ordering, not to the smoothness of every hypersurface: inside collapsed

structure, the level sets of cosmological time can acquire corners while remaining future Cauchy

surfaces (§6.1). Causal-set models and other discrete approaches to quantum gravity are compatible

with CTGP as possible discrete realizations of its generative-ordering principles, but they are not

its ontological foundation. CTGP’s fundamental picture is a continuously advancing generative flow,

not a sequence of discrete frames. Continuity of the progression does not require every physical

quantity to change continuously: in the stochastic single-outcome dynamics of Parts V–X, the quantum

state changes discontinuously at a collapse event, which occurs at an instant of the gapless

progression, not in a gap between instants.



Put simply, an earlier state of the universe, State A, physically, gaplessly, lawfully, and causally

turns into a later state, State B, leaving State A no longer existing. An everyday case shows the

same thing on a small scale. A cup of coffee at 80 °C (State A) cools to 60 °C (State B), passing

through every temperature in between with no jumps. Once it is at 60 °C, there is no 80 °C coffee

still existing anywhere: the coffee that was at 80 °C is now at 60 °C, and the heat it gave off, now

warming the surrounding air, is among the physical consequences of State A that remain. The earlier

state is gone; the coffee, and what State A led to, are not. CTGP says the same of the universe as a

whole.



1.1 Empirical Posture

~~~~~~~~~~~~~~~~~~~~~



CTGP is a thesis about what exists: the present, not the past or the future. Two readings of the

same physics that differ only in this respect make identical predictions for every measurement

(§12.1), so the framework does not claim that any instrument can detect the nonexistence of the

past. Its empirical exposure lies elsewhere: in the requirement that physical law be generable from

the present, which can be refuted (§12.2), and in the consistency of its continuum realization,

which the paper tests (§11).



----------------------------------------------------------------------------------------------------

2. Philosophical Background: Locating CTGP Among Presentism, Eternalism, and the Growing Block

----------------------------------------------------------------------------------------------------



2.1 The Standard Taxonomy

~~~~~~~~~~~~~~~~~~~~~~~~~



Three major ontological positions on time are standardly distinguished in the philosophy of physics

literature. Eternalism (or the 'block universe' view) holds that past, present, and future are all

equally real; the universe is a completed four-dimensional manifold, and 'now' is merely an

indexical — like 'here' — with no special ontological status. Presentism holds that only the present

exists; past and future are not real. The growing block view, associated with C. D. Broad

(Broad 1923) and developed in a relativistic setting by Ellis and Rothman (Ellis & Rothman 2010),

holds that past and present are real but the future is not: reality grows as new events are

generated. A fourth option, the moving spotlight view, keeps the whole block but lets presentness

move through it; Skow (Skow 2015) argues that it is the block universe’s strongest rival, although

he ultimately defends the block.



CTGP occupies a distinctive form of cosmologically grounded presentism, referred to throughout as

generative presentism. Unlike eternalism, CTGP denies the co-existence of past, present, and future.

Unlike growing-block theories, CTGP does not hold that past stages continue to exist; M(σ) is a

formal history, not an accumulating region of spacetime. Earlier states existed when present but no

longer exist. The present alone possesses ontological existence, while causal consequences of prior

states persist through records, memories, radiation fields, material structures, and other inherited

physical encodings. This is the framework's full position on the taxonomy, and it is not re-argued

below: §4.3 and §15.1 address only what CTGP inherits from prior growing-block models, not whether

it is one.



2.2 The Explanatory Challenge for the Block Universe

~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~



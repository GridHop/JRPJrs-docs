# Branching Cosmic-Time Generative Presentism (BCTGP) — Explained

Part 30 of 70 (1,800 words)

state Ψ_{σ₀} on the root, the only domain present at σ₀, the map that sends each domain present at

σ_n to the sequence of transition events along its lineage is a bijection from 𝔅(σ_n) onto ℋ_n

(Definition Q4.7).



Proof. By induction on n. At σ₀ the root is the only domain, and ℋ_0 contains only the empty

history. Suppose the claim holds at σ_n, and let b be the domain present at σ_n with history ω. At

the transition to σ_{n+1}, b generates one successor for each k with Pr(k | Ψ_n(ω)) > 0 (Proposition

17.30): the main-line event continues b, and each other event founds a new domain. The lineage

histories of these successors are the sequences ωk, each obtained once, and they are exactly the

elements of ℋ_{n+1} that extend ω. Distinct histories have disjoint sets of extensions, so the map

at σ_{n+1} is again a bijection. □



Definition 17.35 (Branch weight). In the setting of Proposition 17.34, the branch weight of a domain

b present at σ_n is w(b) = Pr(ω_b | Ψ_{σ₀}), where ω_b is the sequence of transition events along

b’s lineage. For a set A of domains present at σ_n, w(A) = Σ_{b ∈ A} w(b).



Proposition 17.36 (Properties of branch weight). In the setting of Proposition 17.34: (i) w(𝔅(σ_n))

= 1 for every n. (ii) If b is present at σ_n, the domains present at σ_{n+1} whose lineages contain

b’s stage at σ_n have total weight w(b), and the one among them whose last event is k has weight

w(b) Pr(k | Ψ_n(ω_b)). (iii) For every past-tensed proposition φ concerning stages up to σ_m, the

weight of the domains present at σ_n in which φ holds is the same for every n ≥ m and equals the

single-domain CTGP probability that φ holds. (iv) For every set R ⊆ ℋ_n, the weight of the domains

present at σ_n whose lineage histories lie in R equals Pr(R | Ψ_{σ₀}), the probability that

single-domain CTGP assigns to R.



Proof. (iv) follows from Proposition 17.34 and Definition 17.35, and (i) is (iv) with R = ℋ_n. For

(ii), Pr(ω_b k | Ψ_{σ₀}) = Pr(ω_b | Ψ_{σ₀}) Pr(k | Ψ_n(ω_b)), and the probabilities Pr(k | Ψ_n(ω_b))

sum to 1 because W is unitary and Σ_k F_k† F_k = 1. For (iii), φ holds in a domain present at σ_n if

and only if it holds in the member of that domain’s lineage present at σ_m (Propositions 17.22 and

17.26), so the domains in question are the descendants at σ_n of the domains present at σ_m in which

φ holds; applying (ii) n − m times shows that their weight equals the weight of the latter, which by

(iv) is the single-domain probability of φ. □



Proposition 17.37 (Count and weight in repeated trials). In the setting of Proposition 17.34,

suppose that each of the first n transitions admits, in every domain, exactly two events, with

probabilities p and 1 − p, where 0 < p < 1 and p ≠ 1/2. Fix ε with 0 < ε < |p − 1/2|, and let A_n be

the set of domains present at σ_n whose lineages realize the first event in a fraction of the n

transitions that lies within ε of p. Then |A_n| / 2^n → 0, while w(A_n) → 1, as n → ∞.



Proof. By Proposition 17.34 the 2^n domains present at σ_n correspond one-to-one with the 2^n event

sequences, so |A_n| / 2^n is the probability, in n independent trials with probability 1/2 each,

that the relative frequency of the first event lies within ε of p. This tends to 0 by the weak law

of large numbers, since |p − 1/2| > ε. By Proposition 17.36(iv), w(A_n) is the probability of the

same event in n independent trials with probability p each, which tends to 1 by the same law. □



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

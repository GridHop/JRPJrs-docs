# Branching Cosmic-Time Generative Presentism (BCTGP) — Explained

Part 32 of 73 (1,791 words)

b’s stage at σ, is the single-domain CTGP law. No record in one domain depends on the state of

another.



Proof. The first claim follows from Postulate 6(ii) and (iv) and Proposition 17.30, since the main

line’s events are sampled by the single-domain kernel. The second follows from Proposition 17.28. □



Definition 17.33 (Branching persistence). A system persists through a branching with branching value

σ_b if it exists on the shared stage at σ_b. Its version in a successor domain is the system in that

domain whose configuration is the immediate lawful successor of its configuration on the shared

stage. The versions are numerically distinct from one another, none is a part of a system spanning

domains, and each was the system itself at σ_b; identity holds at a stage (§5.2.3).



Proposition 17.34 (Domains and admissible histories). In the discrete model of §Q4, with initial

state Ψ_{σ_0} on the root, the only domain present at σ_0, the map that sends each domain present at

σ_n to the sequence of transition events along its lineage is a bijection from 𝔅(σ_n) onto ℋ_n

(Definition Q4.7).



Proof. By induction on n. At σ_0 the root is the only domain, and ℋ_0 contains only the empty

history. Suppose the claim holds at σ_n, and let b be the domain present at σ_n with history ω. At

the transition to σ_{n+1}, b generates one successor for each k with Pr(k | Ψ_n(ω)) > 0

(Proposition 17.30): the main-line event continues b, and each other event founds a new domain. The

lineage histories of these successors are the sequences ωk, each obtained once, and they are exactly

the elements of ℋ_{n+1} that extend ω. Distinct histories have disjoint sets of extensions, so the

map at σ_{n+1} is again a bijection. □



Definition 17.35 (Branch weight). In the setting of Proposition 17.34, the branch weight of a domain

b present at σ_n is w(b) = Pr(ω_b | Ψ_{σ_0}), where ω_b is the sequence of transition events along

b’s lineage. For a set A of domains present at σ_n, w(A) = Σ_{b ∈ A} w(b).



Proposition 17.36 (Properties of branch weight). In the setting of Proposition 17.34: (i)

w(𝔅(σ_n)) = 1 for every n. (ii) If b is present at σ_n, the domains present at σ_{n+1} whose

lineages contain b’s stage at σ_n have total weight w(b), and the one among them whose last event is

k has weight w(b) Pr(k | Ψ_n(ω_b)). (iii) For every past-tensed proposition φ concerning stages up

to σ_m, the weight of the domains present at σ_n in which φ holds is the same for every n ≥ m and

equals the single-domain CTGP probability that φ holds. (iv) For every set R ⊆ ℋ_n, the weight of

the domains present at σ_n whose lineage histories lie in R equals Pr(R | Ψ_{σ_0}), the probability

that single-domain CTGP assigns to R.



Proof. (iv) follows from Proposition 17.34 and Definition 17.35, and (i) is (iv) with R = ℋ_n. For

(ii), Pr(ω_b k | Ψ_{σ_0}) = Pr(ω_b | Ψ_{σ_0}) Pr(k | Ψ_n(ω_b)), and the probabilities

Pr(k | Ψ_n(ω_b)) sum to 1 because W is unitary and Σ_k F_k† F_k = 1. For (iii), φ holds in a domain

present at σ_n if and only if it holds in the member of that domain’s lineage present at σ_m

(Propositions 17.22 and 17.26), so the domains in question are the descendants at σ_n of the domains

present at σ_m in which φ holds; applying (ii) n − m times shows that their weight equals the weight

of the latter, which by (iv) is the single-domain probability of φ. □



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



Proposition 17.38 (Past-tensed properties cannot be copied). Let σ′ < σ_c ≤ σ. For every non-tensed

proposition φ,



        W_σ instantiates Had(σ′, φ)  ⟺  W_{σ′} ⊨ φ.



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

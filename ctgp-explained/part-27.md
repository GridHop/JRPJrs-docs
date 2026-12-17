# Cosmic-Time Generative Presentism (CTGP) — Explained

Part 27 of 64 (1,794 words)

This is the flash ontology of GRW-type theories, with the wave function read realistically as part

of the present physical state. An alternative reading treats the wave function as nomological, so

that the events are the only physical ontology. On that reading, Tier 2 of the determinacy criterion

(§5.1) would concern the law’s current parameter rather than a physical state, but Tiers 1 and 3 and

every theorem below would be unchanged. Reading 4.3 is adopted because CTGP identifies S_σ as the

present physical state governing successor generation (C-f).



Q4.3 Primitive Events Versus Sharp Relational Properties

~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~



Each transition event k has an associated effect



        E_k = F_k† F_k,



which is a positive operator on H_{phys}. The effect determines the probability of the event: Pr(k |

Ψ_σ) = ⟨W Ψ_σ, E_k W Ψ_σ⟩. The event and the effect are different kinds of thing. The effect is part

of the law. The event is an additional fact: that, of all the events the law made possible, this one

occurred. That additional fact is what single-outcome realism (C-d) asserts and what Everettian

ontology denies.



In particular, an event concerning a relational quantity need not be the possession of a sharp value

of that quantity. In the model of Part VII, an event (i, j, d) is a flash centered on the separation

d between particles i and j, with finite width s. Its occurrence does not make the proposition “the

separation of i and j is d” true.



Proposition 4.4 (Finite-width events do not create sharp values). Let F_k = Σ_r c_k(r) P(r) where

{P(r)} is a complete family of orthogonal invariant projectors and c_k(r) ≠ 0 for every r. If,

before the event, W Ψ_σ is not an eigenvector of a given P(r), then after the event Ψ_{σ′} is not an

eigenvector of P(r) either.



Proof. Since F_k is diagonal in the decomposition {P(r)} with nonzero coefficients, P(r′) Ψ_{σ′} ∝

c_k(r′) P(r′) W Ψ_σ is nonzero exactly when P(r′) W Ψ_σ is nonzero. The set of r′ with nonzero

component is therefore unchanged by the event, and a vector is an eigenvector of P(r) (with

eigenvalue 1 or 0) exactly when that set is {r} or omits r. □



So in the finite-width model the event is a Tier 1 fact, while the sharp-value proposition about

separation remains without a determinate value (Tier 3 of §5.1). The sharp limit s → 0, in which

c_k(r) vanishes for r ≠ d, is the special case in which an event does produce a sharp value. This

distinction answers the objection that a flash ontology merely renames a measurement outcome: the

event is not the readout of a pre-existing value, and not the acquisition of a sharp one, but a

primitive occurrence whose probability the law fixes.



Q4.4 The Complete Ontological State and the Truth Profile

~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~



Definition 4.5 (Complete ontological state). The complete ontological state at stage σ is



        Ω_σ = (S_σ, L_σ),



where S_σ = [Ψ_σ] is the ray of the perspective-neutral state, and L_σ, the Lucretian truth profile,

is a set of past-tensed propositions of two kinds:



    Had(σ″, [Ψ_{σ″}]), read “at stage σ″ the state was [Ψ_{σ″}]”, for σ″ < σ;



    Had(σ″ → σ‴, k), read “in the generation of σ‴ from σ″, transition event k occurred”, for σ‴ ≤

    σ.



The second kind extends the stage-indexed properties Had(σ′, φ) of Parts I–IV (Definition 17.20) to

transitions. This adds no commitment: a transition from σ″ to σ‴ is something that occurred, and the

present world can have been such that it occurred.



Definition 4.6 (Truth-profile update). When the transition σ → σ′ realizes event k,



        L_{σ′} = L_σ ∪ ΔL_{σ→σ′},     ΔL_{σ→σ′} = { Had(σ, [Ψ_σ]), Had(σ → σ′, k) }.



The truths acquired in a transition are exactly two: the state that was present has become past, and

the event that occurred in the transition is something that was the case. The initial condition is

L_{σ₀} = ∅ and S_{σ₀} = [Ψ_{σ₀}].



Q4.5 Admissible Histories

~~~~~~~~~~~~~~~~~~~~~~~~~



The truth profile is not an arbitrary set of past-tensed propositions. It ranges over a space fixed

by the law.



Histories, actuality, and futurity. Three uses of the word history must be kept apart, because the

mathematics speaks of histories in a sense that carries no ontological commitment. The actual past

history at a stage consists of the states and events that have occurred and are now past. Past

stages do not continue to exist; truths about them are grounded in the present world’s Lucretian

profile. The actual history through the present, where that phrase is needed, adds the presently

existing state to its past; it does not mean that the present has already become past. An admissible

history, by contrast, is a mathematical object: a possible sequence of events permitted by the law,

an element of the probability space defined below. The set of admissible histories lists the

alternatives the law permits. It does not represent alternative histories that exist side by side,

and a probability measure on future trajectories describes possible continuations of the present,

not an existing future.



Within CTGP no state or event exists as future. Each state first exists as the present, and each

realized transition becomes part of the actual past only after it has occurred. The actual past is

therefore not a completed structure containing future events: it grows as successive presents are

generated, without revision of what has occurred. What has occurred cannot later become something

else (C-b), although records, memories, and evidence about it can change, which is the distinction

between truth and recoverability (C-i). Only one history is ever realized. At each stage its actual

past consists exclusively of events that have already occurred, and the other admissible histories

are possibilities represented by the law, not additional existing histories. When the text speaks of

a complete history, completeness is relative to a specified finite stage, or to a trajectory used in

probabilistic analysis; it never means that the future has occurred or exists tenselessly.



Definition 4.7 (Admissible histories and complete states). Fix the law and the initial state Ψ_{σ₀}.

Let



        ℋ_n = { ω ∈ 𝒦^n : Pr(ω | Ψ_{σ₀}) > 0 }



be the set of admissible histories of length n, the possible event sequences of nonzero probability.

For ω ∈ ℋ_n write Ψ_m(ω) for the state after the first m events (Ψ_0(ω) = Ψ_{σ₀}), and define its

truth profile



        L(ω) = { Had(σ_m, [Ψ_m(ω)]) : 0 ≤ m < n } ∪ { Had(σ_{m−1} → σ_m, k_m) : 1 ≤ m ≤ n }.



The admissible truth profiles and admissible complete states at stage σ_n are



        ℒ_n = { L(ω) : ω ∈ ℋ_n },     𝔒_n = { ([Ψ_n(ω)], L(ω)) : ω ∈ ℋ_n }.



Theorem 4.8 (Characterization of admissible profiles). A set L of past-tensed propositions belongs

to ℒ_n if and only if all of the following hold:



    (o) *Restricted language.* Every element of L is a past-tensed proposition of one of the two

    forms of Definition 4.5: a state proposition Had(σ_m, [Ψ]) with m ≥ 0 and Ψ ∈ H_{phys}, or a

    transition proposition Had(σ_{m−1} → σ_m, k) with m ≥ 1 and k ∈ 𝒦.



    (a) *One event per transition.* For each m = 1, …, n, L contains exactly one proposition of the

    form Had(σ_{m−1} → σ_m, k).



    (b) *One state per past stage.* For each m = 0, …, n−1, L contains exactly one proposition of

    the form Had(σ_m, [Ψ]).



    (c) *Correct initial state.* The state proposition for σ_0 is Had(σ_0, [Ψ_{σ₀}]).



    (d) *Lawful consistency.* For each m = 1, …, n−1, if L contains Had(σ_{m−1}, [Ψ]) and

    Had(σ_{m−1} → σ_m, k), then F_k W Ψ ≠ 0 and the state proposition for σ_m is Had(σ_m, [F_k W

    Ψ]); and, for the last event k_n, F_{kₙ} W Ψ ≠ 0 where [Ψ] is the state recorded for σ_{n−1}.



    (e) *Past-stage restriction.* Every state proposition in L is indexed to a past stage σ_m with 0

    ≤ m ≤ n−1, and every transition proposition is indexed to a transition σ_{m−1} → σ_m with 1 ≤ m

    ≤ n. Thus L contains no state proposition about the present stage σ_n and no proposition of

    either kind about any later stage.



When these hold, the history ω with L = L(ω) is unique. Moreover, admissible profiles are nested: if

ω ∈ ℋ_n and ω|m is its initial segment of length m ≤ n, then L(ω|m) ⊆ L(ω).



Proof. (⇒) Each condition holds by construction of L(ω) and the definition of ℋ_n. (⇐) By (a),

reading off the event proposition for each transition gives a unique sequence ω = (k_1, …, k_n). By

(c) and (d), induction on m shows that the state proposition for σ_m is Had(σ_m, [Ψ_m(ω)]) and that

each factor of Pr(ω | Ψ_{σ₀}) is nonzero, so ω ∈ ℋ_n. By (o), every element of L is a state or

transition proposition. By (e), its state propositions concern only the stages σ_0, …, σ_{n−1} and

its transition propositions only the n transitions up to σ_n; by (a) and (b), each of these carries

exactly one proposition, namely the one just identified. Hence L = L(ω). Uniqueness follows because

ω is read off from L. Nesting holds because the propositions defining L(ω|m) are among those

defining L(ω). □



Theorem 4.8 makes precise the requirements that a truth profile must meet: propositions of the two

permitted forms only, exactly one realized event per transition, state propositions only about past

stages and consistent with the law, no incompatible state assignments, preservation of acquired

truths, and no claim that an unrealized future event has occurred. The restriction of state

propositions to past stages matters: the present state is part of S, not of the past-tensed profile

L, and a set that added a state proposition about σ_n to an admissible profile would satisfy every

other condition without belonging to ℒ_n. Theorem 4.8 establishes that the Lucretian profile is a

consistent interpretation of the model’s realized histories. It does not establish that Lucretian

properties exist in nature; that is a philosophical thesis of CTGP, which the model shows to be

coherent.



Q4.6 L and S: Dynamical Idleness, Accuracy, and Non-Supervenience

~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~



Proposition 4.9 (Dynamical idleness of L). For any two admissible complete states Ω = (S, L) and Ω*

= (S, L*) with the same S, the joint distribution of the next state and next event is the same.



Proof. The kernel of Definition 4.2 takes Ψ_σ as its only input. □



Corollary 4.10 (The future is conditionally independent of the past given the present). Let 𝔉⁺_σ

denote the possible future trajectory (k_{σ′}, Ψ_{σ′}, k_{σ″}, Ψ_{σ″}, …) after stage σ, regarded as

a random variable. Then for every admissible Ω_σ,



        Pr(𝔉⁺_σ | S_σ, L_σ) = Pr(𝔉⁺_σ | S_σ).



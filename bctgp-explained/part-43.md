# Branching Cosmic-Time Generative Presentism (BCTGP) — Explained

Part 43 of 73 (1,793 words)

    reach [Φ] with nonzero probability and whose next-event distributions differ in total variation

    by exactly λ/6.



    (b) *With one fixed initial condition (s = 0, J = 0).* For every initial state with nonzero

    amplitude on the configuration b−a = 1, c−a = 3 (N ≥ 4), the two histories of Proposition 8.1

    both have nonzero probability under the law of Example 11.3, both reach the same present ray,

    and their next-event distributions again differ in total variation by exactly λ/6.



Proof. A kernel on present states, even a stage-dependent one, assigns the same next-event

distribution to any two histories of equal length that reach the same present ray. It therefore

suffices to exhibit such pairs with different next-event distributions.



(a) Take the histories ω_1 = ((A,B,d), k) and ω_2 = (∅, k) with any d and any flash k. Under the

law, ω_1 applies F_k at its second transition (its first event is on the pair (A,B)), and ω_2

applies F″_k (its first event is ∅). The branch products M_1 = F_k W F_{(A,B,d)} W and M_2 = F″_k W

F_∅ W are invertible, because for s > 0 every Kraus operator of either instrument is invertible

(w(r) > 0 for all r and λ < 1). Define the initial rays [M_1^{−1} Φ] and [M_2^{−1} Φ]. Running each

history from its initial ray returns a vector proportional to Φ, and each transition has nonzero

probability because invertible operators annihilate no nonzero vector. At the present stage, ω_1

calls for {F_k} and ω_2 for {F″_k}. Since W Φ is the configuration state with separations x, y, and

y−x for the pairs (A,B), (A,C), (B,C), the probability of the flash (i, j, d′) is

λ · (1/3) · w(r_{ij} − d′) under {F_k} and λ · q_{ij} · w(r_{ij} − d′) under {F″_k}, where r_{ij} is

the corresponding separation; the probability of ∅ is 1 − λ in both. Summing |λ(q_{ij} − 1/3)| over

the three pairs and over d′ (using Σ_{d′} w = 1) gives λ(1/6 + 1/12 + 1/12) = λ/3, so the total-

variation distance is λ/6.



(b) Take ω = ((A,B,1), (A,C,3)) and ω* = ((A,C,3), (A,B,1)), as in Proposition 8.1. With s = 0 the

Kraus operators of both instruments are multiples of configuration projectors:

F_{(i,j,d)} = √(λ/3) P_{ij}(d) and F″_{(i,j,d)} = √(λ q_{ij}) P_{ij}(d). With J = 0, W is diagonal

in the configuration basis. Under the law, ω applies {F_k} at its second transition (its first event

is on (A,B)), and ω* applies {F″_k} (its first event is on (A,C)). In both cases the second operator

is a nonzero multiple of a configuration projector (√(λ/3) P_{AC}(3) along ω and √(λ/2) P_{AB}(1)

along ω*), and the first is √(λ/3) times the other projector. Since W is diagonal and commutes with

both projectors, and P_{AB}(1) P_{AC}(3) = P_{AC}(3) P_{AB}(1) = |1, 3⟩⟨1, 3| in frame-A

coordinates, the unnormalized final vectors are (λ/3) e^{2iθ(1,3)} ⟨1, 3|ψ_0⟩ |1, 3⟩ and

(λ/√6) e^{2iθ(1,3)} ⟨1, 3|ψ_0⟩ |1, 3⟩, which differ only by a positive factor. Hence, as in

Proposition 8.1: both histories have nonzero probability, because the initial state has nonzero

amplitude on the configuration (x, y) = (1, 3), and both reach the present ray [R_A^{−1}|1, 3⟩]. At

that ray, W Φ is the configuration state (1, 3), and the computation in (a) gives next-event

distributions differing in total variation by λ/6. □



The numerical check (Appendix B, item 12) carries out both constructions explicitly at the

parameters of §8.4, with present configuration (x, y) = (1, 3): in each case the two histories end

at the same present ray with nonzero probability, and the next-event distributions differ in total

variation by 0.1000 = λ/6.



Example 11.3 is a genuine failure of generability relative to the model’s physical state space. The

law depends on a past fact that the present state does not carry, so it is not a Markov kernel on

admissible present physical states, whether the comparison is made across initial conditions or with

the initial condition held fixed. It could be made generable only by adding a record variable, such

as a bit registering whether the first event was on the pair (A, B), to the present physical state.

CTGP permits such an enlargement only if the variable is physically instantiated on the present

stage and has dynamics of its own (C-f). The result is then a different theory with an enlarged

physical ontology, not a forward formulation of the original one. In this sense generability does

independent work: it excludes the history-dependent law on H_{phys} while QRF covariance does not.

The exclusion is an ontological restriction imposed by CTGP, not a mathematical impossibility. Any

history-dependent process becomes Markov on a suitably enlarged state space, for instance by

adjoining a memory bit. What CTGP adds is the requirement that the enlarged state be physically

instantiated in the present, rather than serve as a bookkeeping variable that records the past.



Two further consequences arise from combining CTGP’s commitments with the perspective-neutral

construction. First, requiring every realized event to carry physical states to physical states

makes each collapse operator act on physical states as an invariant, relational operator does

(§7.4). This constrains how a collapse realization of CTGP acts on physical states within the

construction; it does not single out the particular flash ontology of §7.2. Second, for invertible

single-outcome laws the complete past is not a function of the present state (Proposition 4.12),

which gives CTGP’s acknowledged cost (C-c) an exact form.



The answer to the skeptic, then, is that CTGP picks out a proper subclass of QRF-covariant single-

outcome models: those whose laws are Markov kernels on the present physical state, whose determinacy

is frame-invariant, whose truth profiles are admissible and nested, whose events are definitely

ordered, and, within the perspective-neutral construction, whose collapse operators act on physical

states as relational operators do. The model of Part VII shows that this subclass is not empty.



====================================================================================================

PART IX. A Compatibility Program: Quantum Fields, Quantum Clocks, and Quantum Gravity

====================================================================================================



----------------------------------------------------------------------------------------------------

Q12. The CTGP Admissibility Criterion

----------------------------------------------------------------------------------------------------



Parts VI–VIII establish compatibility for a finite, non-relativistic model with spatial quantum

reference frames. Part IX asks how the same commitments can be carried toward relativistic quantum

field theory (RQFT), temporal quantum reference frames, and quantum gravity. It does not redesign

CTGP. It states the commitments to be preserved, turns them into a single admissibility criterion,

proves the results that can be proved now in finite form, and identifies precisely what would have

to be established, and what would count as an obstruction, in each of the three directions. Results

in this Part are labeled by status: theorems and propositions are proved; definitions marked as

proposals are offered for adoption rather than derived; conjectures and target results are open.



Q12.1 The Central Principle and the Commitments to Preserve

~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~



The organizing principle of the program is this:



    CTGP requires one objectively generated physical history. It does not require every observer,

    clock, quantum representation, or mathematical formulation to describe that history in the same

    way.



The principle is already at work in Parts VI–VIII: frame descriptions differ, sometimes as product

versus entangled states (§6.3), while determinacy, truth, and the history measure are frame-

independent (Proposition 5.2, Theorems 5.12 and 5.16). It leaves room for relativistic covariance,

for quantum clocks, and potentially for quantum geometry, without abandoning the central ontology.

It does not guarantee success: some quantum-gravity proposals could be fundamentally incompatible

with CTGP, and no rigorous relativistic single-outcome model with CTGP’s structure yet exists.



The commitments to be preserved are those of §2.3, grouped as follows.



    (P1) *Presentism (C-a):* only the currently generated physical configuration exists.



    (P2) *A single realized history (C-d):* there is one factual sequence of physical outcomes in

    each branch domain.



    (P3) *Generability (C-f):* under the laws, which hold in the present, the complete present

    physical state fixes the probability distribution of successors, without indispensable

    independent future boundary inputs.



    (P4) *Causal inheritance (C-g):* whatever part of history can still affect future physics is

    instantiated in present physical variables.



    (P5) *Relational descriptive freedom (C-j):* different valid reference frames may describe the

    same physical history differently.



    (P6) *Emergent classical cosmic time (C-k):* in the general-relativistic regime where the

    required structure exists, the objective present corresponds to the level sets of a regular

    cosmological time function.



Commitment (P6) is conditional on the classical spacetime admitting the required structure, and it

should not be imposed unchanged on a quantum regime in which classical geometry is undefined (§15).

CTGP’s negative result on density-weighted generation (C-l) constrains every realization: the

extension must not make different regions become real at rates set by local matter density. Local

matter, fields, clocks, and stochastic events may behave differently while belonging to one

underlying generative ordering.



Q12.2 The Criterion

~~~~~~~~~~~~~~~~~~~



Write the ontological state at a generative stage σ as Ω_σ = (S_σ, L_σ), with S_σ the complete

physically instantiated state and L_σ its primitive past-tensed truth profile. A physical extension

must supply a forward transition law K_{σ,σ′}(S_σ, dS′ de) for σ′ > σ, where e denotes the realized

event data of the transition.



Definition 12.1 (CTGP-admissible theory; a proposal). A physical theory is CTGP-admissible on a

specified domain if it has a formulation with the following features.



    (A1) *Present state.* A complete, physically instantiated present state S_σ on each stage of a

    generative ordering.



    (A2) *Forward law.* Transition kernels K_{σ,σ′} that are normalized and satisfy the composition

    relation K_{σ,σ″} = K_{σ′,σ″} ∘ K_{σ,σ′} for σ < σ′ < σ″, with integration over intermediate

    states and concatenation of event data.



    (A3) *One realized history.* A single realized sample path of events in each branch domain, with

    the truth profile updated from it, L_{σ′} = Update(L_σ, S_σ, e, S_{σ′}).



    (A4) *No indispensable future input.* No independent future boundary condition is required, in

    the sense of Parts I–IV (§12.2): future dependence disqualifies only if no empirically

    equivalent forward formulation exists (compare §11).



    (A5) *Causal idleness of the past.* Pr(S_{σ′}, e | S_σ, L_σ) = Pr(S_{σ′}, e | S_σ).



    (A6) *Frame and gauge consistency.* Admissible reference-frame and gauge transformations

    preserve the probabilities and the identities of realized physical events.



    (A7) *Classical realization.* Wherever the domain includes the classical general-relativistic

    regime in which CTGP claims (P6), the generative ordering is realized by the level sets of

    regular cosmological time.



Primitive past-tensed truths may be included in the ontology, but by (A5) they supply no causal

input absent from the complete physical state.



Definition 12.1 is a proposal, not a theorem about any interacting relativistic or quantum-

gravitational theory. Its value is that it turns the broad question whether CTGP can be compatible

with quantum physics into a list of precise mathematical obligations.



Proposition 12.2 (The finite model is CTGP-admissible on its domain). The discrete-stage and

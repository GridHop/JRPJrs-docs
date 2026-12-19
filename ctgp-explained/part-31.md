# Cosmic-Time Generative Presentism (CTGP) — Explained

Part 31 of 66 (1,790 words)

to the two histories of Proposition 4.13 (Proposition 8.1), which share an initial state. □



Case (a) compares descriptions drawn from admissible spaces with different initial conditions. Under

presentism the initial condition is a past fact like any other, so this is the comparison relevant

to CTGP; case (b) shows that the phenomenon also occurs, in a special regime, with the initial

condition held fixed.



Three levels of identity can now be distinguished, and the point at which interpretation enters can

be located exactly.



    *Representational equivalence.* Two descriptions are related by a valid QRF transformation: (C1)

    and (C2) hold, so the two quantum states are reductions of one perspective-neutral state. This

    is a mathematical relation between representations.



    *Dynamical equivalence.* The two frames’ laws are related by the frame-change unitary

    (Definition 5.11), so their probability laws and event records transform consistently

    (Theorem 5.12). This is a mathematical relation between laws.



    *Ontological identity.* The two descriptions concern one realized present and one realized

    history. Within the model, this is membership in one description orbit (Proposition 5.8).



The first two levels are theorems. The step from orbit membership to ontological identity is not a

theorem of quantum mechanics. It is the following interpretive thesis, which is what CTGP adds.



Thesis 5.10 (Orbit realism). Each description orbit of an admissible complete state represents

exactly one realized present together with exactly one realized history. Frame descriptions in one

orbit are descriptions of the same world; descriptions in different orbits are descriptions of

different possible worlds, at most one of which is actual.



Thesis 5.10 gives the precise answer to the question how one can establish that two descriptions

refer to the same realized history rather than assuming it. Four observations make up the answer.



First, given the thesis, identity of history is not an extra posit laid over frame descriptions; it

is a definite condition, (C3), that can fail. Second, it cannot be settled by the quantum state

alone: Proposition 5.9 shows that state correspondence is compatible with different histories, so

identity of history is carried by L, which is a direct argument for including the Lucretian profile

in the complete ontology. Third, correspondence is preserved by the dynamics (Theorem 5.12(c)), so

frames cannot drift into describing different histories, and correspondence is not maintained by

stipulation at each stage. Fourth, whether two descriptions do in fact correspond is an ontological

question, and whether anyone can verify that they do is an epistemic question; §5.5 shows that these

come apart and that Criterion 5.5 is an exact criterion of identity, not in general an

experimentally decidable one.



Q5.3 Valid Transformations of the Law

~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~



Definition 5.11 (Frame-relative laws describing one world). Frame-relative laws (W^A, {F^A_k}) on

H_A and (W^B, {F^B_k}) on H_B describe one world iff W^B = V_{A→B} W^A V_{A→B}^{−1} and

F^B_k = V_{A→B} F^A_k V_{A→B}^{−1} for every k. Equivalently, by Remark 3.8, both are frame forms of

one admissible neutral law.



Theorem 5.12 (Covariance of generation). Let (W, {F_k}) be an admissible neutral law, with frame

forms (W^A, {F^A_k}) and (W^B, {F^B_k}). Let Ψ_{σ_0} ∈ H_{phys}, ψ^A_{σ_0} = R_A Ψ_{σ_0}, and

ψ^B_{σ_0} = R_B Ψ_{σ_0}. Then:



    (a) For every finite sequence ω = (k_1, …, k_n), the probability of ω is the same whether

    computed in frame A, in frame B, or in the neutral description.



    (b) Along every history ω of nonzero probability, the frame-propagated states satisfy

    ψ^B_{σ_j} ≐ V_{A→B} ψ^A_{σ_j} for j = 0, …, n.



    (c) Consequently the probability measure over histories is frame-independent, the sets ℋ_n of

    admissible histories coincide in all frames, and if D^A_{σ_0} and D^B_{σ_0} correspond, then for

    every realized history the descriptions D^A_{σ_n} and D^B_{σ_n} generated from them correspond.



Proof. By induction on n. Suppose ψ^A_{σ_j} ≐ R_A Ψ_{σ_j} and ψ^B_{σ_j} ≐ R_B Ψ_{σ_j}. By Lemma 3.7,

Pr^A(k) = ‖F^A_k W^A R_A Ψ_{σ_j}‖² = ‖R_A F_k W Ψ_{σ_j}‖² = ‖F_k W Ψ_{σ_j}‖², and likewise for frame

B. The updated frame states are R_A Ψ_{σ_{j+1}} and R_B Ψ_{σ_{j+1}} after normalization, which gives

(b). The probability of a sequence is the product of conditional probabilities, which gives (a) and

the equality of the sets ℋ_n. For (c), the truth-profile updates in the two frames add τ_A(ΔL) and

τ_B(ΔL) for the same neutral ΔL, so (C3) is preserved; (C1) is preserved because both frames advance

the same stage index; and (C2) is (b). □



Corollary 5.13 (Failure of same-form laws). If frame B adopts a law with the same matrices as frame

A’s law but written in B’s coordinates, that is, W^B = W^A and F^B_k = F^A_k as matrices, then in

general the two frames assign different probabilities to the same histories and do not describe one

world.



Proof. Such a pair satisfies Definition 5.11 only if W^A and every F^A_k commute with V_{A→B}, which

fails in general. Section 8 gives an instance with total-variation distance 0.180 between the two

measures over histories. □



Corollary 5.13 shows what “valid transformation” excludes: it is not enough for each frame to use a

law that looks natural from its own point of view; the laws must be related by the frame-change

unitary. This is the QRF analogue of requiring that a law be written in covariant form.



Corollary 5.14 (Covariant generability). In every frame A, the future is conditionally independent

of the past given the present:



        Pr^A(𝔉^+_σ | ψ^A_σ, L^A_σ) = Pr^A(𝔉^+_σ | ψ^A_σ),



and this conditional distribution is the image under the frame change of the corresponding

distribution in any other frame B, with event labels unchanged and states mapped by V_{A→B}.



Proof. Apply Corollary 4.10 to the frame-A law, which is an admissible law on H_A because W^A is

unitary and the F^A_k form an instrument (Lemma 3.7). The relation between frames follows from

Theorem 5.12(a)–(b), applied from stage σ onward with initial states ψ^A_σ and

ψ^B_σ ≐ V_{A→B} ψ^A_σ. □



Corollary 5.14 connects CTGP’s generability and causal-inheritance commitments directly to the QRF

formalism. It is not merely that the operators transform covariantly: the very property that makes

the law generable from the present, and that makes the past causally idle beyond what the present

carries, holds in every frame and is preserved by every valid frame change.



Q5.4 Truth Preservation (Task T3)

~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~



Definition 5.15 (Truth in a frame description). A frame-A proposition is true in D^A_σ iff it

belongs to L^A_σ (Tiers 1 and 2 for earlier stages), or it is a present-stage Tier 2 proposition

about [ψ^A_σ] that holds, or it is a Tier 3 proposition whose projector Q^A satisfies Q^A ψ^A = ψ^A

at the relevant stage.



Theorem 5.16 (Truth preservation). Suppose D^A_σ and D^B_σ satisfy Criterion 5.5. Then for every

frame-A proposition p that is determinate in D^A_σ, τ_{A→B}(p) is determinate in D^B_σ and has the

same truth value. Moreover, under the generative law, truth preservation continues to hold at every

later stage of every realized history.



Proof. For members of L, (C3) gives p ∈ L^A iff τ_{A→B}(p) ∈ L^B. For present-stage Tier 2

propositions, (C2) gives [ψ^A] = [φ] iff [V_{A→B} ψ^A] = [V_{A→B} φ]. For Tier 3, Q^A ψ^A = ψ^A iff

(V Q^A V^{−1})(V ψ^A) = V ψ^A, and V Q^A V^{−1} = Q^B by Lemma 3.7. The final clause follows from

Theorem 5.12(c). □



Proposition 5.17 (No revision across frames). For σ < σ″ and any frame A, a past-tensed frame-A

proposition about a stage before σ is true in D^A_σ iff it is true in D^A_{σ″}. The same holds for

its translation into any other frame.



Proof. Admissible profiles are nested (Theorem 4.8), and τ_A is applied element-wise. Combine with

Theorem 5.16. □



Proposition 5.17 combines CTGP’s No Revision of the Past (Proposition 17.22) with frame covariance:

changing frames does not revise the past any more than the passage of stages does.



Q5.5 Ontological Identity, Physical Equivalence, and Observational Indistinguishability

~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~



If L is dynamically idle and corresponds to no present observable, how could anyone determine which

history occurred? The answer requires separating three relations that are easily run together.



Definition 5.18 (Three relations between histories). Fix the law. A complete finite history through

stage σ_n, h = (Ψ_{σ_0}, ω), consists of an initial state and an admissible event sequence of length

n, so that it specifies everything from the initial state through σ_n; write S(h) for its present

state and L(h) for its truth profile. For two complete finite histories h_1 and h_2 of the same

length:



    h_1 ∼_{phys} h_2 (same present physical state) iff S(h_1) = S(h_2);



    h_1 ∼_{hist} h_2 (same realized history) iff L(h_1) = L(h_2);



    h_1 ∼_{obs} h_2 relative to a class 𝒪 of observers and a tolerance ε (observationally

    indistinguishable) iff no procedure available to 𝒪 discriminates h_1 from h_2, given equal prior

    probabilities, with error probability below ε.



Proposition 5.19 (How the relations are ordered). Let 𝒪 be any class of observers whose evidence

consists of the outcomes of measurements on the present state.



    (i) ∼_{hist} implies ∼_{phys}, by accuracy (Proposition 4.11; for n ≥ 1).



    (ii) ∼_{phys} implies ∼_{obs} for every tolerance ε ≤ 1/2, because identical present states

    yield identical statistics for every measurement, so no procedure does better than guessing.



    (iii) ∼_{phys} does not imply ∼_{hist} (Propositions 4.12 and 4.13).



    (iv) More generally, if the present states of h_1 and h_2 have overlap |⟨Ψ(h_1), Ψ(h_2)⟩| = c,

    then with equal prior probabilities no measurement on the present state discriminates them with

    error probability below (1 − √(1 − c²)) / 2 (Helstrom 1976). Histories whose present states are

    close are therefore observationally nearly indistinguishable even when they are not physically

    equivalent.



Proof. (i)–(iii) are as stated. (iv) is the Helstrom bound for discriminating two pure states with

equal priors. □



The relations are thus nested in one direction and strictly separated in the other: same history

implies same present, which implies indistinguishability by present observation, and neither

converse holds. In the model with finite-width flashes, Proposition 4.12 shows that a given present

state can be reached along every event sequence from some initial state, so for present-state

observers every fact in L beyond what S encodes is structurally unknowable, since no surviving

record could establish it (Parts I–IV, §14.6). The numerical search in §8.3 found two distinct

histories whose present states have overlap 0.985, for which the Helstrom bound gives a minimum

error probability of 0.414: the histories are nearly indistinguishable by any present measurement,

though they are different histories.



This is CTGP’s distinction between truth and recoverability (C-i), stated as a theorem about the

model. It also answers the objection that Criterion 5.5 is not operationally checkable when L is

inaccessible. The reply is that Criterion 5.5 is an exact criterion of ontological identity, not a

decision procedure. Agents in different frames check correspondence through records: present

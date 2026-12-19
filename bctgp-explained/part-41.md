# Branching Cosmic-Time Generative Presentism (BCTGP) — Explained

Part 41 of 73 (1,791 words)

t ≤ t′, ω′ ∈ 𝒜_{t′}, and ω is the restriction of ω′ to [0, t] (its events with times at most t),

then ω ∈ 𝒜_t and L_t(ω) ⊆ L_{t′}(ω′).



Proof. As for Theorem 4.8. Conditions (o) and (a) determine a unique record ω; (d) states that ω is

admissible and that every state proposition is the one the law assigns along ω; (b) and (o) exclude

anything else. For nesting, the factorization in the proof of Proposition 9.9 gives

p_{t′}(ω′) = p_t(ω) · c with c ≥ 0, so p_{t′}(ω′) > 0 implies p_t(ω) > 0 and hence ω ∈ 𝒜_t.

Restriction preserves the event propositions with times up to t and the states at all times before

t, so every element of L_t(ω) belongs to L_{t′}(ω′); for t < t′ the later profile also contains the

state proposition at time t, which is why the inclusion can be strict. □



Proposition 9.8 (Reconstruction from an earlier time). For 0 ≤ s < t and ω ∈ 𝒜_t, the present state

S_t = [Ψ_t(ω)] is fixed by the state proposition Had(s, [Ψ_s(ω)]), the event propositions with times

in (s, t], and the law: it is obtained by applying to Ψ_s(ω) the unitary propagation between those

events and the corresponding jump operators.



Proof. Definition 9.3, applied from time s rather than time 0. □



Proposition 9.8 avoids any appeal to a “latest” earlier time, which does not exist in continuous

time: any earlier time s, together with the events since s, suffices.



Proposition 9.9 (Dynamical idleness in continuous time). For t < t′, the conditional law of the

record on (t, t′], given the complete state (S_t, L_t), depends only on S_t. Its density is

e^{−Λ(t′ − t)} ‖J_{k_r} e^{−iH(t_r − t_{r−1})} ⋯ J_{k_{m+1}} e^{−iH(t_{m+1} − t)} Ψ_t‖², where

(t_{m+1}, k_{m+1}), …, (t_r, k_r) are the events in (t, t′].



Proof. Write the unnormalized vector of Proposition 9.4 on [0, t′] as A B Ψ_0, where B carries Ψ_0

to the unnormalized state at time t and A carries the state from t to t′. Then ‖A B

Ψ_0‖² = ‖A Ψ_t‖² ‖B Ψ_0‖² with Ψ_t = B Ψ_0 / ‖B Ψ_0‖, and e^{−Λt′} = e^{−Λt} e^{−Λ(t′ − t)}. The

density on [0, t′] therefore factorizes into the density on [0, t] and the stated factor, which

depends on the past only through Ψ_t. □



Theorem 9.10 (Continuous-time covariance, correspondence, and truth preservation). For a frame A,

let the frame-A description at time t be D^A_t = (t, [R_A Ψ_t], τ_A(L_t)), where τ_A maps

Had(s, [Ψ]) to Had(s, [R_A Ψ]) and Had(s, k) to Had(s, k, E^A_k). Then:



    (a) For every record ω, the densities computed in frame A, in frame B, and in the neutral

    description coincide, so the sets 𝒜_t of admissible records coincide in all frames.



    (b) Along every ω ∈ 𝒜_t, the frame states satisfy [R_B Ψ_s(ω)] = [V_{A→B} R_A Ψ_s(ω)] for all

    s ∈ [0, t].



    (c) Criterion 5.5, with stage replaced by time, Theorem 5.6, and Proposition 5.8 hold for

    continuous-time descriptions, and if the descriptions of two frames correspond at time 0, the

    descriptions generated from them correspond at every later time along every admissible record.



    (d) Truth preservation (Theorem 5.16) and no revision across frames (Proposition 5.17) hold at

    every time.



Proof. (a) By Lemma 3.7, R_A J_k = J^A_k R_A and R_A e^{−iHs} = e^{−iH^A s} R_A on H_{phys}. Hence

the frame-A unnormalized vector of Proposition 9.4, applied to R_A Ψ_0, equals R_A applied to the

neutral one, and its norm is the same because R_A is unitary; likewise for frame B. (b) The same

identities show that the frame-A state at time s is proportional to R_A Ψ_s(ω), and

R_B = V_{A→B} R_A on H_{phys}. (c) The proofs of Theorem 5.6 and Proposition 5.8 use only the

unitarity of the reductions and the bijectivity of the translations, both of which hold here;

preservation of correspondence follows from (a) and (b), because both frames add, at each time, the

translations of the same neutral propositions. (d) The proofs of Theorem 5.16 and Proposition 5.17

carry over verbatim, using (c) and the nesting in Theorem 9.7. □



The numerical check (Table 1) simulated 200 trajectories over total time T = 5 in frames A and B

with common random numbers: the 1,158 events, and their times, were identical in the two frames, and

the final states were related by V_{A→B} to machine precision.



The resulting picture matches CTGP’s description of generation: continuous generative progression of

the present state, punctuated by discrete primitive events, with each moment’s state and each event

becoming part of the past-tensed profile.



Q9.4 What Is Postulated: The Identification of t With Cosmic Time

~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~



The continuous parameter t in Definition 9.1 is the time variable of a non-relativistic dynamics.

Identifying it with CTGP’s generation parameter σ, which in the emergent geometric regime is the

cosmological time function (Parts I–IV, §6), is a postulate of the application, not a result.

Nothing in the model derives cosmic time. What the model shows is conditional: if the generation

parameter is a global time with respect to which the present state is generated by a law of this

form, then the continuous-time model has every property established in Part VI and §9.3. Deriving

the identification would require at least a relativistic version of the dynamics and an account of

how its time parameter is fixed by the cosmological matter distribution; these are the subjects of

§13 and §14, and they remain open (§17.3, O2 and O3). The regularity of cosmological time that the

identification requires is stated precisely in §13.1: the level sets are future Cauchy surfaces in

general, and Cauchy surfaces under the condition of Proposition 13.1.



Q9.5 The Discrete Stages as a Coarse-Grained Description

~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~



The discrete-stage model of Part VI is a coarse-grained description of the continuous one. With

stage duration τ and λ = 1 − e^{−Λτ}, the probability of at least one hit in a stage is the same in

both models. The discrete model differs in two respects: it allows at most one event per stage, and

it places each event at the end of its stage. The probability of two or more hits in one stage is of

order (Λτ)², so the discrete model approximates the continuous one when Λτ is small. The discrete

stages are therefore not a claim that generation proceeds in jumps; they are a sampling of a

continuous process, used in Part VI because finite induction makes every proof exact.



----------------------------------------------------------------------------------------------------

Q10. CTGP’s Further Requirements (Task T5)

----------------------------------------------------------------------------------------------------



Cross-frame consistency is not the whole of CTGP’s demands. A QRF-compatible single-outcome model

must also satisfy definite generative ordering and generability. This section checks these and

related requirements.



Q10.1 Definite Generative Ordering

~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~



Proposition 10.1 (Frame changes act within stages and commute with generation). For every admissible

law, every pair of frames, and every event k, the frame-A and frame-B single-step maps

G^A_k(ψ) = F^A_k W^A ψ / ‖F^A_k W^A ψ‖ and G^B_k satisfy V_{A→B} ∘ G^A_k ≐ G^B_k ∘ V_{A→B}. The

stage index is unchanged by every frame change. The same holds in continuous time, with hit times

unchanged.



Proof. Lemma 3.7, Definition 3.4, and Proposition 9.2(iv). Frame changes are maps H_A → H_B at a

fixed stage or time, and the stage or time index is a parameter of the law, not a quantum degree of

freedom. □



The linear order of stages, and the order of events within a history, are therefore the same in

every frame: event k_j precedes k_{j+1} in every description, and no frame change in this class

superposes the order of events. This satisfies (C-e) for spatial QRFs. The status of this result

should be stated plainly. The ordering is preserved because the stage or time index is a parameter

on which frame changes do not act. That is an assumption of the class of models, not a derivation of

definite order from more basic principles. Whether a definite order can be maintained when the

reference frame is itself a quantum clock is the principal open problem (§14; §17.3, O3).



Q10.2 Generability

~~~~~~~~~~~~~~~~~~



The kernel of Definition 4.2, and the jump process of Definition 9.1, give the distribution of the

next state and event from the present state alone. They use no data from later stages, no final-

state condition, and no global self-consistency condition, so the model is generable in exactly the

sense of (C-f). The state space on which the law acts is H_{phys}, the physically instantiated

present state. The truth profile is not added to it (Proposition 4.9), so generability’s restriction

on enlarging the state space is respected. By Corollary 5.14, the generability property holds in

every frame. The model is stochastic, which the generability constraint of Parts I–IV (§12.2)

explicitly allows.



Q10.3 Open Future and Asymmetry

~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~



At stage σ, L_σ contains no proposition about a later stage (Theorem 4.8(e)), and no proposition

about a later stage is determinate (Definition 5.1). Before a transition there are only kernel

probabilities over possible events; after it there is one realized event and its Had-property. This

matches clause (d) of CTGP’s Definition 17.20 and the claim that the future is ungenerated rather

than merely unknown. Under Postulate 6 the same holds: the branch domains for the alternatives of a

transition are generated only when that transition is generated, so no later stage of any domain

exists before it is generated.



Q10.4 No Relative Facts

~~~~~~~~~~~~~~~~~~~~~~~



Every determinate proposition has the same truth value in every frame (Proposition 5.2 and Theorem

5.16), so the model contains no frame-relative facts. It contains frame-relative descriptions and

relational quantities, which CTGP does not reject (§2.3). Under Postulate 6, a fact that holds in

one branch domain and fails in another is not a relative fact either: it is an absolute fact about

each of two numerically distinct regions of the branching spacetime (Parts I–IV, §10.5).



====================================================================================================

PART VIII. Evaluation

====================================================================================================



----------------------------------------------------------------------------------------------------

Q11. What CTGP Adds Beyond QRF Covariance

----------------------------------------------------------------------------------------------------



A skeptic can grant every theorem above and still ask whether CTGP contributes any substantive

constraint beyond the existence of a QRF-covariant, single-outcome stochastic model with an attached

historical truth profile. It does. The test of whether a commitment adds content is whether it

excludes some model that satisfies everything else. Each of the following commitments passes that

test.



CTGP commitment                 | Formal content in this          | Excludes

                                | framework                       |

--------------------------------+---------------------------------+---------------------------------

Generability (C-f)              | The law is a Markov kernel on   | Laws depending on past facts not

                                | present physical states; Cor.   | carried by the present state

                                | 4.10, Cor. 5.14                 | (Example 11.3)



Single-outcome (C-d)            | Exactly one event per           | Everettian readings on which all

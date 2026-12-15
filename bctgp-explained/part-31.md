# Branching Cosmic-Time Generative Presentism (BCTGP) — Explained

Part 31 of 70 (1,797 words)

events themselves, the “flashes”, as the primitive ontology: the material world consists of the

flashes, and the wave function governs their probabilities. Tumulka (2006) gave a relativistic

version (rGRWf). Allori, Goldstein, Tumulka and Zanghì (2008) analyze the common structure of such

primitive-ontology theories.



The instrument picture gives the generative law a precise meaning. One stage-to-stage transition

applies the deterministic part of the dynamics, then samples an outcome k from the instrument and

updates the state. The pair (new state, outcome) is drawn from a probability kernel that depends

only on the current state, which is the form of law required by CTGP’s generability constraint

(Parts I–IV, §12.2): a law fixing transition probabilities P(S_{σ′} | S_σ) without reference to data

on later stages.



Q2.3 The CTGP Commitments Used Here

~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~



The following CTGP commitments are used below, cited to Parts I–IV. Under Postulate 6 (Parts I–IV,

§5.5), each holds within every branch domain.



    (C-a) *Ontological primacy of the present (Parts I–IV, Postulate 1).* Only the current stage

    exists: within each branch domain, its present stage; for reality as a whole, the present stages

    of all branch domains at a common value of cosmological time (Parts I–IV, §5.5).



    (C-b) *Lucretian truthmakers (Parts I–IV, §5.2.1; Definition 17.20).* “At σ′ it was the case

    that φ” is true at σ iff the present world W_σ instantiates the primitive property Had(σ′, φ).

    The accuracy condition requires that W_σ instantiates Had(σ′, φ) iff W_{σ′} ⊨ φ, and past-tensed

    properties, once acquired, are retained (Parts I–IV, Proposition 17.22, No Revision of the

    Past).



    (C-c) *Non-supervenience.* Past-tensed properties do not supervene on the present’s categorical

    physical configuration: two present states could agree in every categorical respect while

    differing in their pasts (Parts I–IV, §5.2.1).



    (C-d) *Single-outcome realism (Parts I–IV, §10.1).* At each stage, each measurement has exactly

    one realized macroscopic outcome within each branch domain. Relational interpretations that make

    facts relative to observers are not available to CTGP.



    (C-e) *Definite generative ordering (Parts I–IV, §6.4).* Of two causally related stages, one

    precedes the other.



    (C-f) *Generability (Parts I–IV, §12.2).* There is a state S_σ on each stage and a law fixing

    P(S_{σ′} | S_σ) for σ′ > σ without reference to later data. Enlarging the state space is

    legitimate only if the added variables are physically instantiated on the present stage and have

    dynamics of their own.



    (C-g) *Causal inheritance (Parts I–IV, §12.2 and Objection O10).* Whatever part of history can

    still affect the future must already be physically instantiated in the present; two present

    states that agree in every physically instantiated respect have futures governed identically by

    the laws, whatever their histories.



    (C-h) *Continuous generation (Parts I–IV, Abstract and §5.4).* Generation is a continuous

    causal-temporal progression, not a succession of disconnected states.



    (C-i) *Truth versus recoverability (Parts I–IV, §§5.2.1 and 14.6).* Whether something happened

    is settled by the present world’s past-tensed profile; whether anyone can establish that it

    happened depends on surviving records and available signals. Some truths may be structurally

    unknowable.



    (C-j) *Relational descriptive freedom.* Different valid reference frames, clocks, and

    formulations may describe the same physical history differently; CTGP requires one history in

    each branch domain, not one description of it. This includes the frame-relative simultaneity

    surfaces of relativistic observers: each remains a valid way of labeling events, while what

    exists of any of them is only its overlap with the current stage (C-a, C-k).



    (C-k) *Emergent classical cosmic time (Parts I–IV, §6).* In the general-relativistic regime,

    where the structure exists, the generative present is identified with the level sets of a

    regular cosmological time function. This commitment is conditional on the classical spacetime

    admitting that structure; §13.1 states the regularity results precisely.



    (C-l) *No density-weighted generation (Parts I–IV, §11).* Generation laws on which regions

    become real at rates set by local matter density fail CTGP’s consistency analysis; the

    generation rate may vary with cosmic epoch but not across space.



One terminological point prevents a misunderstanding. The model below uses relational quantities:

the transition events concern separations between particles, not positions relative to an external

origin. This is not a relational interpretation in the sense rejected by (C-d). Whether a given

event occurred is an absolute, frame-independent fact; what is relational is the quantity the event

concerns, in the same way that “the distance between two stones is one meter” is an absolute fact

about a relational quantity. A second terminological point concerns the word “frame.” Throughout, a

frame is a reference frame: a system, clock, or observer relative to which other systems are

described. A frame is never a time slice or a stage. Changing frames redescribes one stage without

moving between stages (Proposition 10.1), and the discrete stages of Part VI sample a gapless

generative progression rather than asserting jumps (§9.5).



====================================================================================================

PART VI. The Formalism

====================================================================================================



----------------------------------------------------------------------------------------------------

Q3. Kinematics: Perspective-Neutral States and Frame Reductions

----------------------------------------------------------------------------------------------------



Q3.1 The Perspective-Neutral State Space

~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~



Let G be a finite group with identity e. Consider M + 1 subsystems labeled 0, 1, …, M, each with

Hilbert space ℓ²(G), the space of complex functions on G, with orthonormal basis {|g⟩ : g ∈ G}. The

basis state |g⟩ represents the subsystem having “orientation” g, for example being at site g of a

lattice. This setting is chosen because every statement in it can be proved exactly.



Definition 3.1 (QRF system). The kinematical space is H_{kin} = ℓ²(G)^{⊗(M+1)}. The group acts

diagonally by



        U_h |g_0, g_1, …, g_M⟩ = |h g_0, h g_1, …, h g_M⟩,



and the physical, or perspective-neutral, space is the invariant subspace



        H_{phys} = { Ψ ∈ H_{kin} : U_h Ψ = Ψ for all h ∈ G },  with projector  Π = (1/|G|) Σ_{h∈G} U_h.



A state Ψ in H_{phys} assigns amplitudes only to relations among subsystems: its wave function

satisfies Ψ(h g_0, …, h g_M) = Ψ(g_0, …, g_M) for all h.



Q3.2 Frame Reductions

~~~~~~~~~~~~~~~~~~~~~



Definition 3.2 (Frame reduction). Choosing subsystem A as the reference frame, the frame-relative

space is H_A = ℓ²(G)^{⊗M}, describing the other M subsystems relative to A. The reduction map R_A :

H_{phys} → H_A conditions the frame on the identity orientation and rescales:



        (R_A Ψ)(x_1, …, x_M) = √|G| · Ψ(e, x_1, …, x_M)       (frame A taken as subsystem 0).



Its inverse embeds a frame-relative state into the invariant sector:



        R_A^{−1} φ = |G|^{−1/2} Σ_{a∈G} Σ_x φ(x_1, …, x_M) |a, a x_1, …, a x_M⟩.



The same definitions apply with any other subsystem as the frame, with the remaining subsystems

listed in a fixed order.



Proposition 3.3 (Reductions are unitary). For every subsystem A, R_A is a unitary map from H_{phys}

onto H_A, with inverse given above.



Proof. Let Ψ ∈ H_{phys}. Invariance gives Ψ(g_0, g_1, …, g_M) = Ψ(e, g_0^{−1} g_1, …, g_0^{−1} g_M).

Write φ(x) = Ψ(e, x_1, …, x_M). Then ‖Ψ‖² = Σ_{g₀} Σ_x |φ(x)|² = |G| ‖φ‖², so ‖R_A Ψ‖ = √|G| ‖φ‖ =

‖Ψ‖. Conversely, for any φ ∈ H_A the vector R_A^{−1} φ defined above is invariant (left

multiplication by h permutes the summation index a), and R_A R_A^{−1} φ = φ by direct substitution.

Hence R_A is an isometry onto H_A, that is, unitary. □



Definition 3.4 (Valid frame change). For frames A and B, the frame change is



        V_{A→B} = R_B R_A^{−1} : H_A → H_B.



Proposition 3.5 (Groupoid law). V_{A→B} is unitary; V_{A→A} = 1; V_{B→A} = V_{A→B}^{−1}; and V_{B→C}

V_{A→B} = V_{A→C}.



Proof. Immediate from Proposition 3.3 and Definition 3.4: V_{B→C} V_{A→B} = R_C R_B^{−1} R_B

R_A^{−1} = R_C R_A^{−1}. □



Explicit form. If A is subsystem 0 and B is subsystem 1, then frame-A coordinates are x_j = g_0^{−1}

g_j and frame-B coordinates are g_1^{−1} g_j. Substituting, g_1^{−1} g_0 = x_1^{−1} and g_1^{−1} g_j

= x_1^{−1} x_j, so



        V_{A→B} |x_1, x_2, …, x_M⟩ = |x_1^{−1}, x_1^{−1} x_2, …, x_1^{−1} x_M⟩,



where on the right the first slot is subsystem 0 (frame A) described relative to B. V_{A→B} permutes

basis states, so a superposition over x_1 in frame A becomes, relative to B, a correlated state of

frame A and all other subsystems. This is the familiar QRF effect: a frame-A product state can be a

frame-B entangled state (§6.3).



Q3.3 Invariant Operators and Their Frame Forms

~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~



An operator O on H_{kin} is invariant if U_h O = O U_h for all h. Invariant operators map H_{phys}

to itself.



Definition 3.6 (Frame form). The frame-A form of an invariant operator O is O^A = R_A O|_{Hphys}

R_A^{−1}, an operator on H_A.



Lemma 3.7 (Intertwining). For every invariant O and all frames A, B: V_{A→B} O^A V_{A→B}^{−1} = O^B.

Moreover, for every Ψ ∈ H_{phys}, ‖O Ψ‖ = ‖O^A R_A Ψ‖ and ⟨Ψ, O Ψ⟩ = ⟨R_A Ψ, O^A R_A Ψ⟩.



Proof. V_{A→B} O^A V_{A→B}^{−1} = R_B R_A^{−1} R_A O R_A^{−1} R_A R_B^{−1} = R_B O R_B^{−1} = O^B.

The second statement holds because R_A is unitary and O^A R_A = R_A O on H_{phys}. □



Remark 3.8 (Every frame-A operator is a frame form). Because R_A is unitary, every operator X on H_A

is the frame-A form of an invariant operator, namely R_A^{−1} X R_A on H_{phys} extended by zero on

the orthogonal complement of H_{phys}. (This operator commutes with every U_h because U_h acts as

the identity on H_{phys} and preserves its complement.) The invariance requirement therefore does

not restrict what a single frame can say. It restricts the relation between what different frames

say: if frame A uses X, frame B must use V_{A→B} X V_{A→B}^{−1}, not an operator that merely looks

the same in B’s coordinates. Section 5.3 turns this into the validity condition for frame-relative

laws, and §8 shows numerically that violating it produces a different world.



Remark 3.9 (Covariance is built into the framework, not discovered). By Lemma 3.7 and Remark 3.8,

any law that is well defined on H_{phys} has frame forms related by the frame-change unitaries.

Frame covariance of the dynamics below is therefore a consequence of the perspective-neutral

framework, not an independent finding. The substantive assumption is that the universe is closed, so

that laws act on H_{phys} rather than on H_{kin} with an external frame. The contribution of this

preprint lies elsewhere: in showing that a CTGP interpretation can be placed on such dynamics

consistently, in proving what that interpretation implies, and in identifying what CTGP adds (§11).



----------------------------------------------------------------------------------------------------

Q4. Dynamics, Ontology, and the Complete State

----------------------------------------------------------------------------------------------------



Q4.1 The Generative Law

~~~~~~~~~~~~~~~~~~~~~~~



Stages are indexed by σ in a discrete, linearly ordered set, written σ_0 < σ_1 < σ_2 < …, with σ′

denoting the successor of σ. The discrete index is used in Part VI because every statement about it

can be proved by finite induction; §9 gives the continuous-time form and states how the two are

related.



Definition 4.1 (Admissible generative law). An admissible generative law consists of an invariant

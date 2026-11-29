# Branching Cosmic-Time Generative Presentism (BCTGP) — Explained

Part 26 of 67 (1,789 words)

causal curve in it approaches S, and J⁻(p) ∩ J⁺(S) is compact for each p, so the supremum defining

τ_S(p) is finite and τ_S → 0 along curves approaching S: the cosmological time of I⁺(S) is regular.

Theorem 17.4 then applies to that region, and the same argument with time reversed applies to I⁻(S).

□



Definition 17.24 (Branch-domain tree). A branch-domain tree is a set 𝔅 of branch domains with a root

domain and a parent map π defined on every non-root domain, such that each domain b has a unique

lineage b_0, b_1, …, b_n = b with b_0 the root and π(b_{i+1}) = b_i. Each non-root domain b has a

branching value σ_b, at which its founding event occurs on the stage of π(b); the stages of b are

those with σ > σ_b, and the stage of π(b) at σ_b is shared. For a stage σ and a domain b, Σ_{σ,b}

denotes the stage at σ of the member of b’s lineage that is present at σ.



Definition 17.25 (Hypersurface of reality; cross-domain co-presence). Let 𝔅(σ) be the set of domains

present at σ: the root together with every domain b with σ_b < σ. The hypersurface of reality at σ

is ℛ_σ = ⋃_{b ∈ }_𝔅_{(σ)} Σ_{σ,b}. Let τ_b be the cosmological time function of the lineage

spacetime of b. Events p in the lineage of b and q in the lineage of b′ are co-present iff τ_b(p) =

τ_{b′}(q). The generation parameter is σ = F(τ), with one smooth F, F′ > 0, common to all domains.



Proposition 17.26 (Per-domain tense semantics). For each domain b, Definition 17.20 holds with

W_{σ,b} in place of W_σ and M(σ, b) in place of M(σ), and Corollary 17.21 and Proposition 17.22 hold

for M(σ, b).



Proof. The stages Σ_{σ′,b}, σ′ < σ, form a chain linearly ordered by σ′, because b’s lineage

contains exactly one stage at each σ′. The proofs of Corollary 17.21 and Proposition 17.22 use only

this linear order and the accuracy condition, and go through verbatim. □



Proposition 17.27 (Common zero and cross-domain ordering). (i) If p lies in the shared part of the

lineages of b and b′, then τ_b(p) = τ_{b′}(p). (ii) Co-presence is an equivalence relation on the

events of the tree, and its restriction to any one lineage is the partition of that lineage into

level sets of τ_b. (iii) Assigning each event its value of cosmological time induces a total

preorder on all events of the tree that reduces on each lineage to the order by τ_b.



Proof. (i) The shared part of two lineages is the past of their last common stage, which is closed

under the causal past; every past-directed causal curve from p therefore remains in it, and the

supremum defining τ is taken over the same curves in both lineages. (ii) and (iii) follow because

co-presence is defined by equality of real numbers. □



Remark. Proposition 17.27 realizes the outcome “a common ordering exists” of test problem (G3) in

§Q15.5 for domains whose geometries are definite, with every relabeling the identity.



Proposition 17.28 (Causal isolation of distinct domains). Let p and q lie in different domains,

neither in the shared part of their lineages. Then no causal curve joins p and q.



Proof. The causal past of any event lies in that event’s own lineage, because domains are joined

only along their shared pasts. Since p is not in the lineage of q, p is not in the causal past of q;

symmetrically, q is not in the causal past of p. □



Proposition 17.29 (Qualitative agreement outside the future light cone). Let domain b′ be founded by

an alternative event at a transition slot e of domain b. Suppose the generative law is a network of

causally local instruments satisfying the hypotheses of Theorem Q13.4, and the classical fields obey

hyperbolic equations with finite propagation speed. Then, under Postulate 6(v), there is an isometry

between the complements of J⁺(e) in the lineages of b and b′ that restricts to the identity on the

shared past and carries the events realized in one onto the events realized in the other.



Proof (sketch). The two lineages agree on the shared past and differ on the branching level set only

at e. Order the transition slots outside J⁺(e) by cosmological time. The causal past of each such

slot excludes e, so by induction the two domains agree on it; by Theorem Q13.4(c) the law’s

probabilities for the slot depend only on its predecessor set, and by Postulate 6(v) the same event

is realized in both. The classical field data agree outside J⁺(e) by the domain-of-dependence

property of hyperbolic equations (Geroch 1970). □



Proposition 17.30 (Determined domain set; chancy main line). Let Ψ_σ be the present state of domain

b at a transition with generative law (W, {F_k}). The transition generates one successor state for

each k with Pr(k | Ψ_σ) > 0, namely Ψ^{(k)}_{σ′} = F_k W Ψ_σ / ‖F_k W Ψ_σ‖. This set of successor

states is determined by Ψ_σ and the law; only the index k* of the main-line event is random, with

Pr(k* = k) = ‖F_k W Ψ_σ‖².



Proof. Immediate from Definition Q4.2 and Postulate 6(i)–(ii). □



Proposition 17.31 (Local field equations in a branching spacetime). Let the branching spacetime be

the union of the lineage spacetimes (M_b, g_b), joined along their shared pasts. If each (M_b, g_b)

satisfies G_{μν} = 8πG T_{μν} away from branching events, then every point of the branching

spacetime away from branching events has a neighborhood in which Einstein’s equations hold

unmodified. At a branching event, the discontinuity of T_{μν} in each successor domain is one that

single-domain CTGP already contains; Postulate 6 introduces none beyond it.



Proof. Every point has a neighborhood contained in a single lineage, which is a Hausdorff spacetime,

and the field equations are local. Each successor domain’s state at a branching event is a state

that single-domain CTGP could have generated from the same predecessor, so its stress-energy

discontinuity is one single-domain CTGP already contains (Proposition Q13.16). □



Corollary 17.32 (Observational equivalence of branching and single-domain CTGP). For every domain b

and stage σ, the conditional law of transition events and records along b’s main line after σ, given

b’s stage at σ, is the single-domain CTGP law. No record in one domain depends on the state of

another.



Proof. The first claim follows from Postulate 6(ii) and (iv) and Proposition 17.30, since the main

line’s events are sampled by the single-domain kernel. The second follows from Proposition 17.28. □



Definition 17.33 (Branching persistence). A system persists through a branching with branching value

σ_b if it exists on the shared stage at σ_b. Its versions are its parts in the successor domains;

the versions are numerically distinct from one another, and all are parts of the one persisting

system (§5.2.3).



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

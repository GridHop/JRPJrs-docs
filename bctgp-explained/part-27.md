# Branching Cosmic-Time Generative Presentism (BCTGP) — Explained

Part 27 of 68 (1,797 words)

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

σ_b if it exists on the shared stage at σ_b. Its version in a successor domain is the system in that

domain whose configuration is the immediate lawful successor of its configuration on the shared

stage. The versions are numerically distinct from one another, none is a part of a system spanning

domains, and each was the system itself at σ_b; identity holds at a stage (§5.2.3).



Proposition 17.34 (Domains and admissible histories). In the discrete model of §Q4, with initial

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

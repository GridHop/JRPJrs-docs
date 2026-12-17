# Branching Cosmic-Time Generative Presentism (BCTGP) — Explained

Part 29 of 70 (1,797 words)

Proof. Every stage in ⋃_{σ′<σ} Σ_{σ′} also lies in ⋃_{σ′<σ″} Σ_{σ′}. Nesting is a property of the

formal representation; it does not imply that earlier stages continue to exist. □



Proposition 17.22 (No Revision of the Past). For σ < σ″ and every σ′ < σ, Σ_{σ′} satisfies φ in M(σ)

iff Σ_{σ′} satisfies φ in M(σ″).



Proof. By (c) and (b), Σ_{σ′} satisfies φ in M(σ) iff W_σ instantiates Had(σ′, φ) iff W_{σ′} ⊨ φ.

The same chain holds with σ″ in place of σ. □



Proposition 17.22 is the formal counterpart of the claim in §5.2.1 that losing a record does not

change what happened. Records can degrade between σ and σ″; the represented history of every earlier

stage cannot. Together with the accuracy condition of Definition 17.20(b), Proposition 17.22 is the

formal content of the statement in §5.2.1 that the present universe’s Lucretian profile has

accumulated without loss and covers every detail of its past: condition (b) makes the profile

complete and correct at each stage, and Proposition 17.22 keeps what it represents about every

earlier stage unchanged as generation proceeds.



Proposition 17.23 (Surface-Relative Cosmological Time). Let (M, g) be globally hyperbolic and S a

spacelike Cauchy surface, and let τ_S be the signed Lorentzian distance from S (§6.10.1). Then on

each side of S, τ_S is the cosmological time of that region with S as its past (respectively future)

boundary; it is finite, tends to zero on approach to S, and its level sets are future (respectively

past) Cauchy surfaces. Consequently σ = F(τ_S), with F strictly increasing, is an admissible

generation parameter through S. In an exact FLRW universe with a single bounce, taking S to be the

surface of zero mean curvature at the bounce makes τ_S cosmic time measured from the bounce.



Proof sketch. Restrict to the open region I⁺(S), itself globally hyperbolic. Every past-inextendible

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

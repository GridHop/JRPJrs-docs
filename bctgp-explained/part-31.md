# Branching Cosmic-Time Generative Presentism (BCTGP) — Explained

Part 31 of 74 (1,800 words)

addition, each ℒ_x is linear and generates completely positive, trace-preserving propagators, no

superluminal signaling is introduced. CTGP requires only collapse densities built from local

commuting field polynomials or smeared number/energy densities with spacelike-separated supports

commuting in the AQFT sense; this admissible class satisfies the conditions above, making

hypersurface-path independence a conditional theorem rather than an assumed property. □



Theorem 17.17 (Continuum Limit of Local CP Dynamics). Let ℒ^{(n)} be a sequence of Lindblad

generators built from bounded truncations L_α^{(n)} of a local operator family L_α with UV cutoff

Λ_n → ∞. Assume: (1) L_α^{(n)} → L_α strongly on a common dense domain D; (2)

∑_α L_α† L_α ≤ c_1 H_0 + c_2 I relative to a positive reference Hamiltonian H_0; (3) truncated

semigroups e^{tℒ(n)} are CPTP; (4) initial states satisfy Tr(ρ H_0) < ∞; (5) the limit generator ℒ

generates a strongly continuous contraction semigroup on the trace-class operators, and the states ρ

for which ℒ^{(n)}ρ → ℒρ in trace norm form a core for ℒ. Then, by the Trotter–Kato approximation

theorem, for each finite interval [0,T]: sup_{t ≤ T} ‖e^{tℒ(n)}ρ − e^{tℒ}ρ‖_1 → 0 as n → ∞. Where

the truncation error can be estimated through the reference Hamiltonian, the convergence takes the

quantitative form ‖e^{tℒ(n)}ρ − e^{tℒ}ρ‖_1 ≤ C_T(ε_n(ρ) + δ_n), where ε_n(ρ) = Tr(ρ Π_{>Λn}) is the

UV tail measure and δ_n is the truncation error. The theorem gives the finite-mode-to-continuum

passage the form of a trace-norm convergence statement, supplying the reference Hamiltonian, common

domain, UV tail parameter, and finite-time control under which the claim is precisely posed. □



Proposition 17.18 (Emergent Status of σ Near Planck Scale). For curvature invariants satisfying

|R_{μνρσ}| ≪ M_{Pl}^2, σ exists as a time function whose level sets are future Cauchy surfaces,

given by cosmological time as in §§6.1–6.3, and it is a smooth temporal scalar field wherever the

maximizing congruence is single-valued. Near Planck curvature, the smooth representation may break

down; CTGP then treats σ as the continuum image of an underlying growth ordering variable, with

causal-set counting as the preferred candidate discrete realization. CTGP is therefore fundamental

at the ordering level, not necessarily at the smooth-manifold level: the smooth σ-field is emergent

in the classical regime, and singular classical regions mark breakdown of the continuum

representation rather than breakdown of temporal ordering itself. This avoids a false dichotomy

between “σ is fundamental as a smooth field everywhere” and “CTGP fails wherever classical GR

fails.” □



Proposition 17.19 (Bridge-Model Identifiability Conditions). Let q = Θ F(X) represent a candidate

mapping from physiological state vector X to phenomenological proxy q. The mapping is empirically

meaningful for CTGP’s psychophysical research program only if: (1) it generalizes to held-out

subjects not used in fitting; (2) it remains predictive after nuisance regression controlling for

arousal, task difficulty, medication status, and global signal; (3) it retains predictive power

under causal perturbation (TMS, anesthesia, sleep-stage shifts, focal lesions); (4) nested model

comparison suggests CTGP-style substrate-sensitive models outperform purely functional baselines;

(5) a primary endpoint is pre-registered. These criteria convert the mapping problem from an

unfalsifiable metaphysical claim into a testable research program. Note that identifiability in this

strong sense is required for the psychophysical extension of Appendix D but is not a prerequisite

for the core spacetime ontology of the main text, which stands on its own physics and philosophy-of-

physics merits. □



Definition 17.20 (Tense Semantics). Let W_σ denote the present world at stage σ, and for σ′ < σ let

Had(σ′, φ) denote the primitive property *having been, at stage σ′, such that φ* (§5.2.1), where φ

ranges over non-tensed propositions.



    (a) *Truth condition.* “At σ′ it was the case that φ” is true at σ iff W_σ instantiates

    Had(σ′, φ).



    (b) *Accuracy condition.* For every σ′ < σ, W_σ instantiates Had(σ′, φ) iff W_{σ′} ⊨ φ.



    (c) *Representation.* M(σ) = ⋃_{σ′<σ} Σ_{σ′} is the formal representation of the history carried

    by the present world’s past-tensed profile. For each σ′ < σ, the represented stage Σ_{σ′}

    satisfies φ in M(σ) exactly when W_σ instantiates Had(σ′, φ).



    (d) *Asymmetry.* W_σ instantiates no property grounded in a future stage, since no stage Σ_{σ″}

    with σ″ > σ exists.



Corollary 17.21 (Nesting). For σ < σ″, M(σ) ⊂ M(σ″).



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

boundary; it is finite, tends to zero on approach to S, and its level sets are future

(respectively past) Cauchy surfaces. Consequently σ = F(τ_S), with F strictly increasing, is an

admissible generation parameter through S. In an exact FLRW universe with a single bounce, taking S

to be the surface of zero mean curvature at the bounce makes τ_S cosmic time measured from the

bounce.



Proof sketch. Restrict to the open region I^+(S), itself globally hyperbolic. Every past-

inextendible causal curve in it approaches S, and J^−(p) ∩ J^+(S) is compact for each p, so the

supremum defining τ_S(p) is finite and τ_S → 0 along curves approaching S: the cosmological time of

I^+(S) is regular. Theorem 17.4 then applies to that region, and the same argument with time

reversed applies to I^−(S). □



Definition 17.24 (Branch-domain tree). A branch-domain tree is a set 𝔅 of branch domains with a root

domain and a parent map π defined on every non-root domain, such that each domain b has a unique

lineage b_0, b_1, …, b_n = b with b_0 the root and π(b_{i+1}) = b_i. Each non-root domain b has a

branching value σ_b, at which its founding event occurs on the stage of π(b); the stages of b are

those with σ > σ_b, and the stage of π(b) at σ_b is shared. For a stage σ and a domain b, Σ_{σ,b}

denotes the stage at σ of the member of b’s lineage that is present at σ.



Definition 17.25 (Hypersurface of reality; cross-domain co-presence). Let 𝔅(σ) be the set of domains

present at σ: the root together with every domain b with σ_b < σ. The hypersurface of reality at σ

is ℛ_σ = ⋃_{b ∈ }_𝔅_{(σ)} Σ_{σ,b}. Let τ_b be the cosmological time function of the lineage

spacetime of b. Events p in the lineage of b and q in the lineage of b′ are co-present iff

τ_b(p) = τ_{b′}(q). The generation parameter is σ = F(τ), with one smooth F, F′ > 0, common to all

domains.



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

between the complements of J^+(e) in the lineages of b and b′ that restricts to the identity on the

shared past and carries the events realized in one onto the events realized in the other.



Proof (sketch). The two lineages agree on the shared past and differ on the branching level set only

at e. Order the transition slots outside J^+(e) by cosmological time. The causal past of each such

slot excludes e, so by induction the two domains agree on it; by Theorem Q13.4(c) the law’s

probabilities for the slot depend only on its predecessor set, and by Postulate 6(v) the same event

is realized in both. The classical field data agree outside J^+(e) by the domain-of-dependence

property of hyperbolic equations (Geroch 1970). □



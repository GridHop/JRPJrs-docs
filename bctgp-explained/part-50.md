# Branching Cosmic-Time Generative Presentism (BCTGP) — Explained

Part 50 of 70 (1,797 words)

timed or realized differently. Three implementations can be compared. Center-time ordering, rule

(iii) of Candidate extension 13.27, applies each collapse when the generative present reaches the

center of its region. Completion-time ordering applies it only when the whole region lies in the

generated past. A physical realization replaces each postulated instrument by the reading of a probe

coupled locally to the field and derives the instrument from the coupled dynamics. Propositions

13.29 and 13.31 state what holds for the second and the third.



Proposition 13.29 (Completion-time ordering). In Candidate extension 13.27, replace rule (iii) by

the rule that the collapse at x is applied when the generative present reaches T(x) + τ, the largest

value of T on its support, collapses being applied in order of increasing T(x) + τ.



    (a) *Same law.* Because every smearing has the same half-width τ, the completion-time order of

    every configuration is its center-time order. The two rules therefore define the same joint law

    of centers and outcomes on every domain of finite four-volume, and the same measure on infinite

    histories in the setting of Proposition 13.28(f).



    (b) *Surviving properties.* Parts (a), (b), (c), (e), and (f) of Proposition 13.28 hold for the

    completion-time rule, with the same proofs.



    (c) *Forward generation from the generated past.* When the collapse at x is applied, its support

    lies in the region T ≤ T(x) + τ, which has already been generated, and φ(h_x) is a function of

    the Cauchy data of the field on the level set T = T(x) + τ within the compact set in which that

    level set meets the causal future of O_x.



    (d) *Varying half-widths.* If the half-width varied from center to center, the two rules would

    order some configurations differently. Lemma 13.26(b), which concerns translates of a single

    region, would then apply to neither rule, and part (b) of Proposition 13.28 would need a

    separate proof for whichever rule was used.



Proof. (a) T(x) + τ < T(x′) + τ exactly when T(x) < T(x′), so the two rules apply the same

instruments in the same order. (b) This follows from (a). (c) Every point of O_x has T ≤ T(x) + τ.

Let Σ be the level set T = T(x) + τ. Since T increases strictly along future-directed causal curves,

a point of Σ in the causal past of O_x lies in O_x. The solution Eh_x vanishes outside the union of

the causal past and the causal future of O_x, so on Σ it vanishes outside the intersection of Σ with

the causal future of O_x, which is compact because Σ is a Cauchy surface and O_x is compact. The

formula for φ(h_x) in the proof of Proposition 13.28(d) then involves only the Cauchy data in that

set. (d) With half-widths τ_x that depend on the center, the order of the values T(x) + τ_x differs

in general from the order of the values T(x). □



Completion-time ordering thus changes when, in the generative succession, each collapse is applied,

and it changes no probability. It removes the feature that a collapse is applied before part of its

region has been generated. It does not supply a mechanism: the collapse is still an instantaneous

update of the state on one level set by a function of field data in a region whose size is set by ℓ

and τ, and its outcome refers to a field configuration that by then lies in the generated past.



Gapless pointers. Section 13.6 derives a two-outcome instrument from a gapless two-level detector.

The Gaussian collapse is obtained in the same way from a pointer with a continuous reading, in the

manner of von Neumann’s measurement model (see Wiseman & Milburn 2010). Write the causal propagator

as E(f, h) = E_{ret}(f, h) − E_{ret}(h, f), where E_{ret}(f, h) = ±∫ f (G_{ret} h) dVol_g, G_{ret}

is the retarded fundamental solution of the field equation, and the sign is fixed by the convention

for E. Then E_{ret}(f, h) = 0 unless the support of f meets the causal future of the support of h.

For a finite configuration of centers x_1, …, x_n with smearings h_k = h_{xₖ} and regions O_k, set

Γ_{kl} = E_{ret}(h_k, h_l). Thus E(h_k, h_l) = Γ_{kl} − Γ_{lk}, and Γ_{kl} = 0 unless O_k meets the

causal future of O_l; the diagonal entries Γ_{kk} are in general nonzero. Attach to center k a

pointer, one canonical degree of freedom with [q_k, p_k] = i and no Hamiltonian of its own, coupled

to the field through the interaction density p_k h_k(x) φ(x), and let its reading be a value of q_k

obtained after its coupling has ended. Proposition 13.31 gives the Born-rule statistics of the

readings; whether the readings are definite events is a separate question, taken up after its proof.

Let η_k(q) = (2πσ_k²)^{−1/4} exp(−q²/(4σ_k²)). The pointer is pre-chirped if it is prepared in the

state exp(iΓ_{kk} p_k²/2) η_k, a Gaussian state whose position and momentum are correlated so as to

cancel the pointer’s back-reaction on its own reading.



The following lemma supplies the geometric input for infinite configurations of centers.



Lemma 13.30 (Finitely many causal antecedents). Let (M, g) be an FLRW spacetime with a big-bang

singularity, M = (0, T_{max}) × S with T_{max} ≤ ∞ and g = dT² − a(T)² γ, where a is smooth and

positive and (S, γ) is a complete Riemannian three-manifold of constant curvature, so that T is the

cosmological time. Write π(p) ∈ S for the comoving position of a point p. Fix τ > 0, ℓ > 0, and t_0

> τ, and let the region of centers be the set of points x with t_0 < T(x) < T_{max} − τ, the upper

bound being absent if T_{max} = ∞. For such x, let R_x be the set of points p with |T(p) − T(x)| ≤ τ

and a(T(p)) d_γ(π(p), π(x)) ≤ ℓ, which lies in M and contains the support of the smearing h_x of

Candidate extension 13.27(ii).



    (a) For every compact set K ⊂ M, the centers x whose sets R_x meet the causal past J⁻(K) lie in

    a compact subset of M, which has finite four-volume.



    (b) Let the centers form a Poisson process with intensity λ dVol_g on the region of centers.

    Almost surely every compact set contains only finitely many centers, and then, for every finite

    set S of centers, the set S⁻ of centers whose regions meet the causal past of the union of the

    regions O_k, k ∈ S, is finite.



Proof. (a) Let t_K be the largest value of T on K. The level set Σ = { T = t_0 − τ } is a Cauchy

surface, because t_0 − τ > 0, and in a globally hyperbolic spacetime the intersection of the causal

past of a compact set with the causal future of a Cauchy surface is compact. Hence A = J⁻(K) ∩ { T ≥

t_0 − τ } is compact, and so is its projection π(A) ⊆ S. Suppose that R_x meets J⁻(K) at a point p.

Then T(p) ≥ T(x) − τ > t_0 − τ, so p ∈ A, and T(x) ≤ T(p) + τ ≤ t_K + τ, because T increases along

future-directed causal curves. The value T(p) lies in the compact interval [t_0 − τ, t_K], on which

a has a positive minimum a_*, so the condition a(T(p)) d_γ(π(p), π(x)) ≤ ℓ gives d_γ(π(x), π(A)) ≤

ℓ/a_*. The set N of points of S within γ-distance ℓ/a_* of π(A) is closed and bounded, hence compact

by the Hopf–Rinow theorem. Therefore x lies in the compact set [t_0, t_1] × N, where t_1 is the

smaller of t_K + τ and T_{max} − τ, and a compact set has finite four-volume. (b) The intensity

measure is finite on compact sets, so the number of centers in a compact set is a Poisson variable

with finite mean and is finite almost surely. Exhausting M by countably many compact sets shows

that, almost surely, every compact set contains finitely many centers. For a finite set S of

centers, the union K of the regions O_k ⊆ R_{xₖ}, k ∈ S, is compact, and S⁻ lies in the compact set

of part (a), which then contains finitely many centers. □



The lemma uses the FLRW structure: the product form of M, the positive minimum of the scale factor

on compact time intervals, and the completeness of the spatial sections. It is not claimed for

arbitrary globally hyperbolic spacetimes.



Proposition 13.31 (Collapse by gapless pointers). Let φ be the free field of §13.6 on a globally

hyperbolic spacetime, in a state ω, and consider any finite configuration of centers, admissible or

not, with pointers as just described.



    (a) *Foliation-independent coupled dynamics. Ordered by any Cauchy time function, the coupled

    propagator* from before all couplings to after them is the same unitary,



        U = exp(−(i/2) Σ_{k,l} Γ_{kl} p_k p_l) exp(−i Σ_k p_k φ(h_k)).



    After the coupling, the pointer positions are



        U† q_k U = q_k + φ(h_k) + Σ_l Γ_{kl} p_l,



    where, as in U, φ is the field of the uncoupled theory. These operators commute with one

    another. Each q_k commutes with the interaction after the coupling of pointer k has ended. The

    joint law of the readings, and the field state conditional on them, therefore do not depend on

    when or in what order the pointers are read, provided that each is read after its own coupling

    has ended.



    (b) *Outcome law.* For pre-chirped pointers, the readings y_1, …, y_n have the characteristic

    function χ(s), the expectation of exp(i Σ_k s_k y_k) for s ∈ ℝⁿ, given by



        χ(s) = ω(W(Σ_k s_k h_k)) exp(−½ Σ_k σ_k² s_k² − ½ Σ_l b_l² / (4σ_l²)),



    with b_l = Σ_{k≠l} s_k Γ_{kl}. In a quasi-free state with vanishing one-point function, the

    readings are jointly Gaussian with covariance Σ + diag(σ_k²) + Σ_l g_l g_lᵀ / (4σ_l²), where Σ

    is the covariance of the smeared fields, (g_l)_k = Γ_{kl} for k ≠ l, and (g_l)_l = 0. Without

    the pre-chirp, (g_l)_l = Γ_{ll}, so the readings acquire further terms from each pointer’s back-

    reaction on its own reading.



    (c) *Unread channel.* With all readings summed over, the field undergoes the composition, in any

    order, of the unread Gaussian collapses of φ(h_1), …, φ(h_n) with widths σ_1, …, σ_n

    (Proposition 13.15), with or without the pre-chirp and for every configuration. The

    energy–momentum and the stress–energy injected are therefore those of Proposition 13.16, added

    over the collapses.



    (d) *Agreement with sequential collapse.* If the configuration is admissible, then for pre-

    chirped pointers the joint law of the readings, together with the conditional field state, is

    that of the Gaussian collapses of φ(h_k) with widths σ_k (Proposition 13.12) applied in any

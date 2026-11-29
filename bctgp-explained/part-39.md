# Branching Cosmic-Time Generative Presentism (BCTGP) — Explained

Part 39 of 66 (1,799 words)

slots, finitely many outcomes per slot, and bounded operators. It constructs a probability measure

over infinite histories; it does not assert that the conditional quantum state converges to a limit

after infinitely many events. Past-finiteness is natural in regulated models, and it is the defining

property of causal sets grown from a beginning, whose generative orders are the natural labelings of

the growth process (§15.2(iii)). In the numerical check (Appendix B, item 14), the law on an order

ideal computed from that ideal’s instruments alone agrees with the marginal of the full law to

within 1.1 × 10⁻¹⁶, as part (a) requires.



A relativistic extension of Theorem 13.4 must supply, in addition, at least the following.



    (E1) *Localization.* Instruments attached to spacetime regions rather than to abstract slots,

    with continuous outcome spaces handled by measure-valued instruments.



    (E2) *Causal locality of operations.* The Kraus operators by which events update the state must

    be localized in the corresponding regions, so that, by microcausality, those attached to

    spacelike-separated regions commute. This is a requirement on the operators themselves. It does

    not by itself make the instruments causally admissible (Example 13.10).



    (E3) *Operational causal order.* The predecessor relation must coincide with the causal

    precedence that is relevant to signaling, and the actual instruments and their compositions must

    be shown not to signal outside it. Commutativity of field observables and localization of Kraus

    operators are not enough for this (Example 13.10). For extended regions it requires a

    measurement framework that excludes Sorkin-type signaling, such as the probe-based schemes of

    Fewster and Verch (2020) and Polo-Gómez, Garay and Martín-Martínez (2022); Theorem 13.9 verifies

    it for gapless detector networks on a free field.



    (E4) *Continuum limit.* A limit in which the countable, past-finite slot structure is replaced

    by spacetime regions, with the history measure surviving the limit as a point process or

    measure-valued construction.



    (E5) *Generative hypersurfaces.* The level sets of cosmological time (§13.1) must define order

    ideals of the event structure. This requires a convention for events whose regions straddle a

    level set, and, for generability, a physically instantiated present state on each level set.

    Proposition 13.7 does not derive a preferred cosmic-time slicing; it shows only that any

    generative order of the events yields the same history measure.



    (E6) *Interactions and renormalization.* The instruments must arise from an interacting,

    renormalized field dynamics rather than being posited.



Proposition 13.7 settles none of (E1)–(E6). It shows that the step from finitely many to countably

many events, with a single history measure independent of the generative order, raises no difficulty

of its own. Section 13.6 shows that a finite network of gapless detectors on a free relativistic

field satisfies (E1)–(E3), and (E5) when its coupling regions are separated by level sets of

cosmological time, and §13.7 extends this to spontaneous Gaussian collapses of smeared fields on a

fixed family of regions. Section 13.10 extends it further to collapses at Poisson-distributed

locations, conditionally on causal orderability, and §13.9 gives a sufficient condition for (E3)

that does not depend on free fields. (E4) and (E6) remain open.



Q13.6 A Relativistic Construction: Gapless Detectors on a Free Field

~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~



The requirements (E1)–(E3) and (E5) can be met exactly in one relativistic setting: finite networks

of gapless two-level detectors coupled linearly to a free scalar field on a fixed globally

hyperbolic spacetime. In this measurement model the realized events are detector outcomes triggered

by specified couplings, not spontaneous flashes; the spontaneous version is discussed in §13.7.



Setting. Let φ be a free real scalar field on a globally hyperbolic spacetime (M, g), obeying a

linear hyperbolic field equation. For real test functions f and h, the smeared fields satisfy [φ(f),

φ(h)] = i E(f, h), where E is the causal propagator, the difference of the advanced and retarded

fundamental solutions (sign conventions aside). Its key property is that E(f, h) = 0 whenever no

causal curve joins the supports of f and h (Wald 1994; Hollands & Wald 2015). Write W(f) = exp(i

φ(f)) for the Weyl operators, which satisfy



        W(f) W(h) = e^{−(i/2) E(f,h)} W(f + h),     W(−h) W(g) W(h) = e^{i E(h,g)} W(g).



The field may be in any state ω; where a formula needs one, ω is a quasi-free state with vanishing

one-point function, such as the vacuum, for which ω(W(g)) = exp(−½ ω(φ(g)²)).



Definition 13.8 (Gapless detector network). A gapless detector network consists of finitely many

two-level detectors j = 1, …, n. Detector j has a coupling region O_j, a real test function f_j

(smooth and compactly supported) with support in O_j, and a coupling constant λ_j. It starts in the

state |0⟩, interacts through the unitary U_j = exp(i λ_j σ_x^{(j)} ⊗ φ(f_j)), and is then read out

by a projective measurement of σ_z^{(j)}. The regions are causally orderable: the transitive closure

≺ of the relation “O_i meets the causal future of O_j”, for i ≠ j, is a strict partial order.



Gapless means that the detector has no internal Hamiltonian while it interacts. The time-ordered

propagator generated by a coupling λ_j χ_j(t) σ_x ∫ F_j φ then differs from U_j only by a phase,

because the commutators of the interaction at different times are multiples of σ_x² = 1. Since U_j =

cos(λ_j φ(f_j)) + i σ_x sin(λ_j φ(f_j)), the instrument induced on the field by detector j has Kraus

operators



        K^j_0 = cos(λ_j φ(f_j)),     K^j_1 = i sin(λ_j φ(f_j)),



which are bounded functions of the smeared field in O_j and satisfy (K^j_0)† K^j_0 + (K^j_1)† K^j_1

= 1. The nonselective update of detector j acts on Weyl operators by multiplication with a number:



        N_j*(W(g)) = ⟨0| U_j† (W(g) ⊗ 1) U_j |0⟩ = cos(λ_j E(f_j, g)) W(g).



This follows from the second Weyl relation, applied separately to the two eigenvalues s = ±1 of σ_x,

each occurring with probability 1/2 in |0⟩. A unitary kick W(α f_j) acts in the same diagonal way:

W(−α f_j) W(g) W(α f_j) = e^{i α E(fⱼ,g)} W(g).



Theorem 13.9 (Gapless detector networks). In a gapless detector network on a free field, for any

state of the field:



    (a) *Realized-history consistency.* The probability of every complete outcome history, and the

    corresponding conditional state, are the same for every foliation, that is, for every linear

    extension of ≺.



    (b) *Operational no-signaling, including Sorkin configurations.* Let X be a set of detectors,

    and let j ∉ X be a detector with E(f_j, f_x) = 0 for every x ∈ X; this holds in particular when

    no causal curve joins O_j to any O_x. Then the joint law of the outcomes of the detectors in X

    is the same whether detector j is operated with any coupling λ_j, replaced by a kick W(α f_j),

    or not operated at all, whatever other detectors are operated before, between, or after them.



    (c) *Explicit statistics.* If detector B is preceded by detectors j_1, …, j_r whose outcomes are

    not conditioned on, and the field is in a quasi-free state with vanishing one-point function,

    then



        P(B reads 1) = ½ − ½ exp(−2 λ_B² ω(φ(f_B)²))



        · Π_{k=1}^r cos(2 λ_B λ_{jₖ} E(f_{jₖ}, f_B)).



Proof. (a) If two regions are incomparable, no causal curve joins them, so E(f_i, f_j) = 0, the Weyl

operators W(s f_i) and W(t f_j) commute for all s and t, and so do all bounded functions of φ(f_i)

and φ(f_j). The Kraus operators of incomparable detectors therefore commute. Theorem 13.4 applies,

in the form for bounded Kraus operators noted in the proof of Proposition 13.7, in the GNS

representation of the state.



(b) Compute the joint law of X in the Heisenberg picture, along any foliation. Every detector

outside X is marginalized, so it contributes its nonselective update N_k*. Every detector in X

contributes a selective update K† (·) K with K = cos(λφ(f_x)) or i sin(λφ(f_x)); each of these maps

a Weyl operator W(g) to a linear combination of Weyl operators W(g + c f_x) with real c. Starting

from the identity W(0), the operator under evaluation is therefore at every step a finite linear

combination of Weyl operators W(g) with g in the real span V_X of { f_x : x ∈ X }. Each nonselective

update of a detector k ∉ X multiplies such a W(g) by cos(λ_k E(f_k, g)). For k = j, E(f_j, g) = 0

for every g ∈ V_X by linearity, so the factor is 1, and the same holds for a kick. Detector j

therefore drops out of the joint law of X.



(c) Write sin²(λ_B φ(f_B)) = ½ − ¼ (W(2λ_B f_B) + W(−2λ_B f_B)). Each preceding detector,

marginalized, multiplies W(±2λ_B f_B) by cos(2 λ_B λ_{jₖ} E(f_{jₖ}, f_B)), and ω(W(±2λ_B f_B)) =

exp(−2 λ_B² ω(φ(f_B)²)). □



Part (b) is the statement that matters for CTGP, and its scope should be stated exactly. It is

state-independent; it holds for arbitrary smooth, compactly supported real smearings within finite,

causally orderable networks, under the free-field and gapless-detector assumptions; and it holds in

Sorkin’s configuration. There, Alice’s region A is causally separated from Bob’s region B, while an

intermediate region C overlaps the causal future of A and the causal past of B. A gapless detector

at C cannot carry Alice’s choice to Bob, because its nonselective update multiplies each Weyl

operator by a number instead of spreading it. Part (c) makes this explicit: Bob’s statistics depend

on a preceding detector only through the factor cos(2 λ_B λ_j E(f_j, f_B)), which equals 1 for every

detector causally separated from B. The essential property is that the nonselective update is

diagonal on Weyl operators. It holds for gapless linear couplings with any such smearing. It can

fail for detectors with internal dynamics during the interaction, and de Ramón, Papageorgiou and

Martín-Martínez (2021) find that spatially extended non-relativistic detector models can propagate a

field’s initial conditions faster than light. The conclusion agrees with detector-based measurement

theory, in which updates induced by local probe couplings avoid Sorkin-type signaling (Polo-Gómez,

Garay & Martín-Martínez 2022; compare Fewster & Verch 2020).



Three things should be distinguished in interpreting the theorem: the spacetime support O_j of the

detector–field interaction; the location and timing of the detector’s readout; and the effective

instrument on the field obtained by conditioning on that readout. Theorem 13.9 concerns the third.

It proves causal properties of the effective field instruments of the network, assuming that each

detector is read out after its interaction and treating the detector as an idealized probe. When a

coupling region is extended, a fully spacetime-local implementation of the detector together with

its readout would require further modeling of the probe itself. This qualification concerns physical

realization; it does not affect the algebraic proof.



Theorem 13.9 is exact within its model, and the numerical checks below only illustrate it. Exactness

within a model is not physical completeness. The model assumes a fixed spacetime, a free field,

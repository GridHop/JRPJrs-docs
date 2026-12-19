# Branching Cosmic-Time Generative Presentism (BCTGP) — Explained

Part 45 of 73 (1,794 words)

independence of the foliation of I. Summing ‖v‖² over the outcomes of the slots after I and using

completeness of their instruments gives ‖v_I(α_I)‖², which involves only instruments in I. (c) Apply

(b) with I = ↓X, which is an order ideal containing X; the marginal on X is a marginal of the law of

α_I. □



Corollary 13.5 (Foliation-invisibility of the generative order in causally local finite models). In

a causally local event structure, suppose CTGP’s generative order is one particular foliation λ*.

Then every event proposition about any order ideal has the same probability whether computed along

λ* or along any other foliation. The realized assignment α is a single object, which different

foliations merely order differently; once the truth profile indexes events by slot rather than by

stage number, the complete profile after the whole region has been generated is the same set of

propositions whichever foliation is taken as generative.



Proof. Theorem 13.4(a)–(b). □



Corollary 13.5 is established for finite event structures under the stated locality assumption, not

for arbitrary relativistic quantum dynamics. It is the realized-history counterpart of CTGP’s

observational equivalence (Parts I–IV, §12.1): within causally local finite models, under the

commutation assumption of Definition 13.3, the choice of generative foliation has no empirical

signature, and a single realized history can be represented on any family of hypersurfaces without

multiplying the number of histories. If each K^x_a is invariant under a symmetry group in the sense

of §3, Lemma 3.7 applies slot by slot, and Theorem 13.4 holds in every frame.



Foliation-independent probabilities do not by themselves establish that any foliation is

ontologically privileged. What Corollary 13.5 shows is that privileging one foliation is empirically

invisible under the stated assumptions. That one foliation is in fact generative is CTGP’s

interpretive thesis, supplied separately, in the same way that Thesis 5.10 supplies the ontological

reading of description orbits.



The locality condition cannot be dropped. In the numerical check (Appendix B, item 14), a brickwork

arrangement of eight two-outcome instruments on six qubits has 136 foliations, and all of them

assign identical probabilities to all 256 outcome histories, to within 7 × 10⁻¹⁸. Changing the

instruments outside the predecessor set of a slot changes that slot’s marginal by at most 8 × 10⁻¹⁶.

But if two slots treated as spacelike act on overlapping qubits, so that their operators fail to

commute, the two orders assign history measures that differ by total-variation distance 0.165.



Theorem 13.4 must also be read with a caveat specific to quantum field theory. Part (c) is a

statement about the abstract order ≺: it says that outcomes do not depend on instruments outside a

designated predecessor set, not that relativistic operational no-signaling holds for arbitrary

spacetime regions or measurement procedures. The two coincide only if ≺ is the operationally

relevant causal order. For idealized point-like slots it is. For extended regions, however, the

transitive closure of “overlaps the causal future of” can relate two regions that are in fact

spacelike-separated, and naive local measurement rules then permit superluminal signaling

(Sorkin 1993). A relativistic version of the theorem therefore needs a measurement framework in

which operations localized in regions respect relativistic causality; frameworks of this kind exist

in algebraic quantum field theory (Fewster & Verch 2020; Bostelmann, Fewster & Ruep 2021). The

finite theorem is an analogue of the relativistic result, not that result itself.



The relativistic target can now be stated precisely.



Target result 13.6 (Relativistic realized-history consistency). For a regulated relativistic single-

outcome model on a fixed globally hyperbolic background, given by a hypersurface-dependent family of

completely positive maps ℰ_{Σ_1→Σ_2} together with instruments assigning probabilities to realized

events between hypersurfaces, establish: (i) existence and normalization of the event-history

measure; (ii) composition consistency for nested regions; (iii) compatibility of operations in

spacelike-separated regions, in a framework free of Sorkin-type signaling; (iv) consistent

restriction of event histories to overlapping regions; and (v) a well-defined single-outcome

realization. Then prove that the probability of every common event-history proposition is

independent of the admissible intermediate hypersurface decomposition, and that the CTGP truth

profile updates consistently from the realized history.



Theorem 13.4 proves this for finitely many slots and finite-dimensional operators, Proposition 13.7

(§13.5) extends it to countably many slots with finite pasts, and Theorem 13.9 (§13.6) establishes

its measurement-model version for finite networks of gapless detectors on a free relativistic field.

The assumptions of the relativistic version must be made precise enough not to assume the

conclusion.



Q13.5 Toward the Relativistic Case: Countable Event Structures and the Remaining Assumptions

~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~



One step beyond Theorem 13.4 can be taken now: from finitely many event slots to countably many,

provided every slot has only finitely many predecessors.



Proposition 13.7 (Countable past-finite event structures). Let (E, ≺) be a countable partially

ordered set in which every slot x has a finite predecessor set ↓x. Let H be a Hilbert space with

initial state Ψ_0, and attach to each slot an instrument with finitely many outcomes and bounded

Kraus operators, such that the Kraus operators of incomparable slots commute. Then:



    (a) There is a unique probability measure P on the product σ-algebra of the space ∏_{x∈E} A_x of

    complete outcome assignments (the σ-algebra generated by cylinder sets) whose marginal on every

    finite order ideal I is the law P_I(α_I) = ‖v_I(α_I)‖² of Theorem 13.4.



    (b) E admits generative orders, that is, enumerations x_1, x_2, … in which every initial segment

    is an order ideal. Sequential generation along any generative order reproduces P, so P does not

    depend on which generative order is chosen.



    (c) For every finite set X ⊆ E, the marginal of P on X depends only on the instruments in the

    finite predecessor set ↓X.



Proof. Theorem 13.4 and its proof apply verbatim to bounded Kraus operators on an arbitrary Hilbert

space, since they use only finite products of operators and the completeness relation. (a) If I ⊆ J

are finite order ideals, I is an order ideal of the finite structure J, so by Theorem 13.4(b) the

marginal of P_J on I is P_I. Every finite set X lies in the finite order ideal ↓X, and finite order

ideals are closed under finite unions, so {P_I} is a consistent family indexed by a directed set

that exhausts E. Since every A_x is finite, the Kolmogorov extension theorem yields a unique

probability measure P on ∏_{x∈E} A_x with these marginals. (b) Enumerate E as e_1, e_2, …, and for

k = 1, 2, … append the elements of the finite set ↓e_k that have not yet been listed, in an order

compatible with ≺. Every predecessor of such an element lies in ↓e_k and is listed earlier, so every

initial segment is an order ideal, and every element is eventually listed. Sequential generation

along any generative order assigns the law P_I to each initial segment I (Theorem 13.4(b)), and

hence, by the uniqueness in (a), the measure P. (c) The marginal of P on X is the marginal of

P_{↓X}, which by Theorem 13.4(b) involves only the instruments in ↓X. □



Proposition 13.7 removes the finiteness of the event set while keeping discreteness: countably many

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

linear hyperbolic field equation. For real test functions f and h, the smeared fields satisfy

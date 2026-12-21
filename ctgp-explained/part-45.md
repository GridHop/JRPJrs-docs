# Cosmic-Time Generative Presentism (CTGP) — Explained

Part 45 of 67 (1,787 words)

    for that function to be smooth (Candidate extension 13.27). In FLRW spacetimes with a big-bang

    singularity the isometries fixing a point form a compact group, the rotations about the comoving

    worldline through it, so the obstruction of Proposition 13.24 does not arise. By symmetry, the

    stress–energy injected by a collapse then singles out the cosmic rest frame. Cosmological time

    could also fix the order of conflicting collapses covariantly.



    (vi) *A mediating field.* Bedingham (2011) obtains a Lorentz-covariant collapse dynamics free of

    the divergences of point-like collapse by letting the collapse act through an additional

    relativistic field. Whether a construction of this kind can be represented generably on CTGP’s

    hypersurfaces is open.



    (vii) State-dependent smearings would make the unread dynamics nonlinear in the state. Theorem

    13.17, which concerns linear maps, would then no longer apply, and such rules are not pursued

    here.



The CTGP-specific conclusion should be stated carefully. Route (v) uses only structure that CTGP

already posits, and §13.11 shows that it addresses both obstructions consistently: the resulting

dynamics is complete and normalized on every domain of finite four-volume, it can be generated

forward along cosmological time in its free-field representation, and it admits no signaling between

causally separated regions for the operations it covers. But it gives cosmological time a dynamical

role. The collapse law, and in principle its observable consequences, would then refer to the

generative foliation, which would change from empirically invisible, as in Corollary 13.5, to a

physical hypothesis subject to test, the dynamical case of §14.6. The same holds for thinning in

generative order in route (iii). Whether CTGP should accept such a role is a decision about the

framework, not a result. Section 13.11 therefore develops route (v) as an explicitly labeled

candidate extension, so that what it would assert and predict can be assessed, and does not adopt

it. Without it, the remaining covariant options are routes (iv) and (vi) and a formulation of local

collapse that does not attach an extended region to a point. None of these has yet been given for

fields in a form that CTGP can adopt.



The numerical checks (Appendix C.1, item C3) use a massless field in 1 + 1 dimensions, with causal

diamonds of half-size 0.5 as regions. For these smearings the causal propagator can be computed

exactly, and it vanishes exactly for causally separated regions. Poisson counts have mean 96.00 and

variance 96.35 at expected value 96. At intensity 1.5, the fraction of admissible configurations

falls from 0.599 to 0.015 as the box side grows from 1 to 2.5, below the bound of Proposition 13.22

throughout. Over 300 admissible configurations, with 1265 collapses and 1176 distinct linear

extensions, the outcome covariances agree to 1.8 × 10⁻¹⁵. In direct Hilbert-space computations for

three-collapse configurations, the history laws of different linear extensions agree to 4.8 × 10⁻¹⁶,

and the characteristic function matches the closed form to 1.8 × 10⁻¹⁴. For two overlapping regions,

the variance shift is E(h_1, h_2)²/(4σ_1²) to ten digits, and the two orders differ in total

variation by 0.057.



Q13.11 A Candidate Extension: Collapse Guided by Cosmological Time

~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~



This subsection develops route (v) of Remark 13.25 as a candidate extension of CTGP. It is not

adopted. It gives cosmological time a role in the collapse law, which CTGP’s postulates do not

contain, and accepting that role would be a decision about the framework (§14.6). The purpose is to

state exactly what the extension would assert, what can be proved about it, what it would predict,

and how far it can be realized by a physical coupling.



Lemma 13.26 (Cosmological-time order and causal order). Let T be a time function, and suppose that

every collapse region lies in a slab of cosmological time around its center, O_x ⊆ { p :

|T(p) − T(x)| ≤ τ }.



    (a) If T(x_j) − T(x_i) > 2τ, then O_i does not meet the causal future of O_j. Ordering collapses

    by the cosmological time of their centers therefore agrees with causal precedence for every pair

    whose centers differ in cosmological time by more than 2τ.



    (b) In Minkowski space with T = t, suppose the regions are translates of one compact convex

    region that is symmetric under time reflection about its center. If O_j meets the causal future

    of O_i but O_i does not meet the causal future of O_j, then t(x_i) < t(x_j). Consequently, on

    every admissible configuration, ordering by the times of the centers is a linear extension of

    the causal order.



Proof. (a) T increases strictly along future-directed causal curves, and every point of O_i has

T ≤ T(x_i) + τ < T(x_j) − τ, which is at most the value of T at every point of O_j. (b) Write

vectors as a = (a⁰, a^s), with a^s the spatial part, and let O_k = O + x_k, d = x_j − x_i, and

D = O − O. Then O_j meets the causal future of O_i exactly when d ∈ J^+ + D, with J^+ the closed

future cone, and O_i meets the causal future of O_j exactly when −d ∈ J^+ + D. The set D is convex

and invariant under a ↦ −a, and, because O is symmetric under time reflection, it is also invariant

under (a⁰, a^s) ↦ (−a⁰, a^s). Suppose d⁰ ≤ 0 and d = k + w with k ∈ J^+ and w ∈ D. Then

w⁰ = d⁰ − k⁰ ≤ d⁰ ≤ 0. The set D contains (−w⁰, −w^s) and (w⁰, −w^s), and hence, by convexity,

w′ = (w⁰ − 2d⁰, −w^s), because w⁰ ≤ w⁰ − 2d⁰ ≤ −w⁰. Then −d − w′ = (k⁰, −k^s), which lies in J^+, so

−d ∈ J^+ + D and the relation is mutual. A one-way relation therefore forces d⁰ > 0. On an

admissible configuration every relation between regions is one-way, and the causal order is the

transitive closure of these relations, so it increases the time of the centers. □



Candidate extension 13.27 (Collapse guided by cosmological time; not adopted). Let (M, g) be an FLRW

spacetime with a big-bang singularity, so that its cosmological time T is regular, coincides with

the FLRW time, is smooth, and has Cauchy surfaces as level sets (§13.1), and let φ be the free field

of §13.6. The candidate is stated for this class only. For other spacetimes with regular

cosmological time, a smooth smearing law built from T and g alone would first have to be specified.



    (i) *Locations.* Collapse centers form a Poisson process with intensity λ dVol_g in the region

    T > t_0, as in Definition 13.20, where t_0 > τ is fixed by condition (ii). If the universe

    recollapses at a finite cosmological time T_{max}, the region is t_0 < T < T_{max} − τ, so that

    every collapse region lies in the spacetime.



    (ii) *Smearing law.* Each smearing h_x is built from T and g alone and is supported in the slab

    |T − T(x)| ≤ τ: h_x(p) = c χ((T(p) − T(x))/τ) ψ_0(d_x(p)²/ℓ²), where d_x(p) is the proper

    distance, within the level set of p, from the comoving worldline through x, χ and ψ_0 are fixed

    smooth functions with ψ_0 supported in [0, 1), and c is a constant. The radius ℓ and the

    earliest time t_0 of item (i) are chosen so that, for every center with T(x) > t_0, the slab

    stays away from the big bang and the support lies within a normal neighborhood of the worldline

    in every level set it meets, that is, inside the injectivity radius of those level sets, which

    is infinite for flat and open FLRW slices and equals π times the curvature radius for closed

    ones. There d_x² is smooth, so h_x is a smooth test function of compact support; the distance

    itself can fail to be smooth at cut points, which this choice excludes.



    (iii) *Ordering rule.* Collapses are applied in order of increasing T(x); ties have probability

    zero.



    (iv) *Update.* Each collapse is the Gaussian collapse of φ(h_x) with width σ

    (Proposition 13.12).



The parameters are λ, τ, ℓ, σ, c, and t_0.



Proposition 13.28 (Properties of the candidate extension).



    (a) *Completeness.* Every finite configuration of centers, admissible or not, receives a

    normalized joint law of outcomes. The candidate therefore defines an unconditional collapse

    dynamics on the full Poisson configuration space of any domain of finite four-volume.



    (b) *Agreement with the causal-order dynamics.* The ordering rule agrees with causal precedence

    for every pair of collapses whose centers differ in cosmological time by more than 2τ. In the

    flat local model of Lemma 13.26(b), the law coincides with that of Theorem 13.21 on every

    admissible configuration, and the candidate extends it to the remaining configurations.



    (c) *No signaling for the covered operations.* In any finite configuration, let Y be a set of

    collapses, and let j be an operation, inserted at any position in the sequence, whose Kraus

    operators commute with every W(g), g in the span of the h_y with y ∈ Y, the other operations

    being the law’s collapses or Weyl-diagonal operations. Then the unconditioned joint law of the

    outcomes in Y does not depend on whether j is performed. This holds in particular when j is

    localized in a region causally separated from every O_y.



    (d) *Forward generation in the free-field representation.* The collapse at x is a function of

    φ(h_x), which equals the symplectic product of Eh_x with the Cauchy data of the field on the

    level set T = T(x). It can therefore be applied when the generative present reaches T(x), and

    the centers in each successive slab of cosmological time are drawn from that slab alone. The

    process is generated forward along cosmological time from the present field state and the

    realized events, with no future input. This is forward generation of the mathematical

    description; it is not a fully local dynamical implementation, because the support of h_x

    extends to T(x) + τ.



    (e) *Preferred-frame structure.* Each collapse changes the expected renormalized stress–energy

    tensor by T^{cl}[Eh_x]/(4σ²) (Proposition 13.16(d)), which is invariant under the rotations

    about the comoving worldline through x. In the flat local model with rotation-invariant

    smearings, the mean four-momentum injected per unit four-volume is λ ΔP(h), a fixed timelike

    vector at rest in the cosmic frame. This is a property of field expectation values and a

    theoretical prediction of the free-field model, not by itself a measurable signature (see the

    discussion of measurable signatures below). The order that the rule assigns to law collapses

    among themselves, by contrast, affects only the joint law of their outcomes: their unread

    channels commute, so reordering law collapses among themselves, without changing their positions

    relative to other operations, leaves every unconditioned statistic of those other operations

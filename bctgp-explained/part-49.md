# Branching Cosmic-Time Generative Presentism (BCTGP) — Explained

Part 49 of 70 (1,794 words)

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

    unchanged. For two collapses with E(h_i, h_j) ≠ 0 whose centers differ in cosmological time by

    at most 2τ, the joint law of the outcomes depends on which center is earlier in cosmological

    time (Proposition 13.23). When such centers are spacelike-separated, different inertial frames

    would order them differently, so the ordering rule produces cosmic-frame-dependent correlations

    among collapse outcomes.



    (f) *Infinite histories when past regions are finite.* Suppose that every past region D_t = { p

    : t_0 < T(p) ≤ t } has finite four-volume, as in spatially closed FLRW spacetimes; every level

    set of T has four-volume zero. Then almost surely only finitely many centers lie in each D_t and

    no two share a value of T, so the centers form a sequence x_1, x_2, … ordered by T, which is

    finite if the region of centers has finite four-volume and infinite otherwise. There is a unique

    probability measure on the corresponding histories of marked centers, finite or infinite, whose

    marginal on the centers and outcomes in each D_t is the law of part (a) for the domain D_t. This

    projective consistency holds for the nested past regions D_t. It does not hold for an arbitrary

    subdomain D of finite four-volume: collapses outside D that precede some of those in D change

    the state before them, so the marginal of the global law on D differs in general from the law of

    part (a) for D, which applies only the collapses in D. If these regions have infinite four-

    volume, as in spatially infinite FLRW spacetimes, every slab of cosmological time contains

    infinitely many centers almost surely, so its collapses cannot be applied one after another in

    order of T, and the existence of a global process is open.



Proof. (a) A finite sequence of normalized instruments composes to a normalized instrument. (b)

Lemma 13.26 and Theorem 13.21(a). (c) Theorem 13.17 with Corollary 13.18; the conditions of the

theorem do not depend on how the order of the operations was chosen. (d) For a free field on a

globally hyperbolic spacetime, φ(h) = ∫_Σ ((Eh) ∇_{nφ} − φ ∇_n(Eh)) dΣ for every Cauchy surface Σ,

up to a sign fixed by the convention for E (Wald 1994), and the level sets of T are Cauchy surfaces

by assumption. The statement about the centers is Theorem 13.21(e). (e) Proposition 13.16(c) and

(d), the rotational symmetry of h_x, and Campbell’s formula give the energy–momentum. The unread

channels commute because each multiplies every Weyl operator by a number, so their duals commute on

the Weyl operators and, being normal, on the von Neumann algebra those operators generate, which

contains every observable of the field. The order dependence of the joint outcome law is Proposition

13.23. (f) Since Vol_g(D_t) is finite, the Poisson count in D_t is finite almost surely, and since

level sets have four-volume zero, ties in T have probability zero. Given the past, the next center

is the first Poisson point above the current value of T, by the complete independence of the Poisson

process, or there is no further center, an outcome of probability exp(−λ v(t′)) at the current value

t′, where v(t′) is the four-volume of the part of the region of centers with T > t′; this

probability is positive when v(t′) is finite. Including that terminal state, both the kernel for the

next center and the Born-rule kernel for the next outcome are measurable on standard Borel spaces,

and the Ionescu-Tulcea theorem gives a unique measure on histories with these kernels. Its marginal

on D_t is the law of part (a) for D_t, because every collapse in D_t precedes every collapse outside

it, and the later collapses, with their outcomes summed over, are trace-preserving. For an arbitrary

subdomain this argument fails at its first step, since collapses outside the subdomain can precede

collapses inside it. A Poisson process of infinite intensity measure on a slab has infinitely many

points there almost surely. □



In the numerical checks (Appendix C.1, items C3(g) and C3(h)), ordering by the times of the centers

is a linear extension of the causal order in all 300 admissible configurations of item C3(c), as

Lemma 13.26(b) requires for causal diamonds. In a Sorkin-type configuration whose two intermediate

law collapses overlap, so that it is not admissible, applying the collapses in order of time leaves

the target’s binned law unchanged, to within 1.6 × 10⁻¹⁵, when a kick, a Gaussian collapse, or an

unsharp Lüders instrument, which is not Weyl-diagonal, is applied in a region causally separated

from the target. If an unsharp Lüders instrument replaces the first intermediate collapse, the kick

shifts the target law by 8.1 × 10⁻⁴. In the tested configuration, the cosmological-time ordering

rule produces no signaling for the specified interventions. The Lüders control shows that this

conclusion cannot be extended to arbitrary intervening instruments. In item C3(e), the unread

channels of two overlapping collapses give the same final state in either order, to 6.8 × 10⁻¹⁵,

although the joint laws of their outcomes differ.



Four limits of Proposition 13.28 should be stated. First, part (d) establishes computability from

present Cauchy data, not physical causal locality. A smeared free-field observable can always be

rewritten through the causal propagator as an observable on a single Cauchy surface, but the

collapse of φ(h_x) concerns the field smeared over a region that extends to cosmological time T(x) +

τ, so its physical localization is extended in time, and a fully local dynamical implementation of

the center-time rule, for instance through a coupled field, has not been given; Propositions 13.29

and 13.31 below examine two alternatives. Second, part (c) covers the stated class of operations. It

does not show that arbitrary physically implementable interventions can be inserted without

detectable effects of the ordering rule: an intervention whose region interferes, within 2τ in

cosmological time, with a law collapse is ordered relative to it by the rule, and the joint

statistics can then depend on that order, as in Proposition 13.23. In the realization of Proposition

13.31, where the law’s collapses and the interventions are all realized by gapless pointers, no rule

orders them, and this limit does not arise. Third, the correlation structure of part (e) is a

statement about the collapse outcomes, which CTGP treats as primitive occurrences. It shows that the

event statistics depend on the cosmic frame; it does not by itself show measurable Lorentz

violation. By part (e), no unconditioned statistic of other operations reveals the order of law

collapses among themselves, so whether these correlations induce operationally detectable signatures

requires an explicit account of how collapse outcomes are recorded in accessible observables. The

candidate preferred-frame effects identified so far are the energy–momentum injection of part (e)

and the order effects for interfering interventions described under the second limit; neither has

yet been shown to be measurable, as explained below. Fourth, no-signaling and Lorentz invariance are

different properties. Four notions must be kept apart: a Lorentz-invariant law, which refers to no

frame; a covariant formulation with additional background structure, here the cosmological time,

which is covariant under all isometries but not Lorentz-invariant on scales where that structure

matters; preferred-frame effects, which are physical consequences of such structure that single out

the background frame, such as the energy–momentum injection of part (e), and which amount to

measurable Lorentz violation only once an operational prediction for them is given; and superluminal

signaling, which is excluded for the operations of part (c). The candidate contains preferred-frame

structure and satisfies operational no-signaling for the class of interventions covered by

Proposition 13.28(c). Whether a complete physical implementation remains non-signaling under

arbitrary admissible interventions is open, and so is the quantitative question whether its

preferred-frame effects are experimentally viable.



Predicted preferred-frame effects and measurable signatures. The energy–momentum statement of

Proposition 13.28(e) is a theoretical prediction of the free-field model about expectation values:

per unit four-volume, the collapses inject on average the four-momentum λΔP(h), which is at rest in

the cosmic frame. In a laboratory moving with velocity β, in units of c, relative to that frame,

this four-vector has energy component γλΔP⁰ and momentum component −γλΔP⁰ β, so the injected

momentum is a fraction |β| of the injected energy and points against the laboratory’s motion. If the

cosmic frame is identified with the rest frame of the cosmic microwave background, relative to which

the Solar System moves at about 370 km/s (Planck Collaboration 2020), then |β| ≈ 1.2 × 10⁻³. This is

a predicted preferred-frame effect. It is not a demonstrated measurable Lorentz-violation signature,

for four reasons. First, the prediction concerns a free scalar field, whereas an apparatus is made

of matter, for which no collapse law has been given (L2, D7). Second, an operational prediction

needs an account of how the apparatus couples to the field, so that the injected energy–momentum

appears in a recorded quantity: a heating rate of a sample, a stress–energy response, or a

directional effect, such as a mean momentum transfer aligned with the velocity of the cosmic frame,

which an Earth-fixed apparatus would see modulated with the sidereal day. Third, the size of any

such effect depends on λ, σ, τ, ℓ, and c, which are not fixed. Fourth, any predicted signal must be

compared with the experimental bounds on collapse-induced heating (Bassi et al. 2013) and on

preferred-frame effects (Kostelecký & Russell 2011). Until these are supplied, the energy–momentum

injection is a stated prediction of the candidate, not an established observable consequence, and

the same holds for the other effects named in the third limit.



Timing and physical realization. The first limit raises the question whether the collapses can be

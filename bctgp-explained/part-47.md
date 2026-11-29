# Branching Cosmic-Time Generative Presentism (BCTGP) — Explained

Part 47 of 66 (1,799 words)

    a law of marked centers. Neither an enumeration of the centers in order of T nor finiteness of

    the past regions is needed. This is a probability law for the readings, which are the outcome

    records. It is not a present quantum state containing infinitely many pointers, and no such

    state is constructed here. The law is compatible with a single-outcome reading, in which each

    record is one definite event, but it does not establish the physical generation of infinitely

    many actual events, one present after another, in an infinite volume; that infinite-volume

    generability is open.



    (g) *Forward generation for finite configurations.* For a finite configuration, let each pointer

    be prepared when the generative present reaches the smallest value of T on its region and read

    when it reaches the largest, which are T(x) − τ and T(x) + τ for the smearings of Candidate

    extension 13.27. Between successive presents, the field then propagates by its field equation

    with the local source Σ_k p_k h_k, each pointer interacts only within its region, and each

    reading concerns a single pointer whose coupling has ended. The present state at each value of

    T, consisting of the field and the pointers whose couplings have begun, conditioned on the

    readings already made, is a density operator, and the law of the next increment depends only on

    it. The readings and conditional states are those of parts (a)–(d). For the Poisson centers of

    Candidate extension 13.27 on a spatially closed FLRW spacetime, only finitely many pointers

    begin before any given value of T, almost surely, so the construction applies at every present.

    On spatially flat or open FLRW spacetimes, infinitely many pointers begin in every slab of

    cosmological time, and a complete stochastic dynamics for a present state containing them is not

    constructed here; for these spacetimes part (f) supplies the law of the records only.



Proof. (a) The coupling commutes with every p_k, so the momenta are conserved, and in their joint

spectral representation the field is driven, for each value of the momenta, by the classical source

j = Σ_k p_k h_k. For a free field driven by a classical source of compact support, the interaction-

picture propagator through the support of the source is W(−j) times the phase exp(−(i/2) E_{ret}(j,

j)). To see this, order the coupling by a Cauchy time function and split j into pieces j_1, …, j_N

supported in successive thin slabs. The slab unitaries are W(−j_a) up to corrections that vanish as

the slabs are refined, and by the first Weyl relation W(−j_N) ⋯ W(−j_1) = exp(−(i/2) Σ_{a>b} E(j_a,

j_b)) W(−j). For a > b and slabs that do not overlap, the support of j_b does not meet the causal

future of the support of j_a, so E_{ret}(j_b, j_a) = 0 and E(j_a, j_b) = E_{ret}(j_a, j_b). The

phase therefore tends to exp(−(i/2) E_{ret}(j, j)) as the slabs are refined, the terms with a = b

vanishing in the limit, and E_{ret}(j, j) = Σ_{k,l} Γ_{kl} p_k p_l does not refer to the time

function. Since U is unitary and the q_k commute, so do the U† q_k U. To compute them, conjugate q_k

first by the phase factor, which adds Σ_l Θ_{kl} p_l with Θ = (Γ + Γᵀ)/2, and then by exp(−i Σ_l p_l

φ(h_l)), which adds φ(h_k) + ½ Σ_l E(h_k, h_l) p_l, the commutator series terminating because E is a

number; and Θ_{kl} + ½ E(h_k, h_l) = Γ_{kl}. After the coupling of pointer k has ended, the

interaction density no longer contains p_k, so it commutes with q_k, and measuring q_k then has the

same effect as measuring it at the end. (b) Because exp(−iΓ_{kk} p_k²/2) q_k exp(iΓ_{kk} p_k²/2) =

q_k − Γ_{kk} p_k, expectations in the pre-chirped states equal expectations in the states η_k with

q_k replaced by q_k − Γ_{kk} p_k. The readings thus become q_k + φ(h_k) + Σ_{l≠k} Γ_{kl} p_l in the

state ω ⊗ η_1 ⊗ ⋯ ⊗ η_n. Then Σ_k s_k y_k corresponds to φ(Σ_k s_k h_k) + Σ_l (s_l q_l + b_l p_l), a

sum of commuting terms, and for the Gaussian η_l, ⟨exp(i(s q_l + b p_l))⟩ = exp(−½ (s² σ_l² +

b²/(4σ_l²))). The covariance is the quadratic term in s of the logarithm. Without the pre-chirp, the

term Γ_{kk} p_k remains in the k-th reading. (c) In the momentum representation of the pointers, U

acts for each value of the momenta as a phase times exp(−i Σ_k p_k φ(h_k)), which is the product of

the single kicks exp(−i p_k φ(h_k)) up to a phase. Tracing out the pointers integrates over the

momenta with the density Π_k |η̂_k(p_k)|², where η̂_k is the momentum-space wave function of η_k;

the pre-chirp does not change this density. Each factor is the kick density γ of Proposition

13.15(b) with σ = σ_k, so the unread channel is the composition of the unread Gaussian collapses,

which commute (proof of Proposition 13.28(e)). Proposition 13.16 gives the energy–momentum. (d) A

Gaussian collapse of φ(h_k) with width σ_k is the instrument obtained from an unchirped pointer by

the instantaneous coupling V_k = exp(−i p_k φ(h_k)) followed by reading q_k: its Kraus operator for

the reading y is ⟨y|V_k|η_k⟩ = η_k(y − φ(h_k)), the operator K_y of Proposition 13.12. For collapses

applied in the order 1, …, n, the first Weyl relation gives V_n ⋯ V_1 = exp(−(i/2) Σ_{k>l} E(h_k,

h_l) p_k p_l) exp(−i Σ_k p_k φ(h_k)). In a linear extension of the causal order of an admissible

configuration, if l precedes k then O_l does not meet the causal future of O_k, so Γ_{lk} = 0 and

Γ_{kl} = E(h_k, h_l). Hence Σ_{k,l} Γ_{kl} p_k p_l = Σ_k Γ_{kk} p_k² + Σ_{k>l} E(h_k, h_l) p_k p_l,

and the diagonal part of the phase in U cancels the pre-chirp. U applied to the pre-chirped pointers

therefore gives the same joint state of the field and the pointers as V_n ⋯ V_1 applied to the

unchirped ones, and the readings and conditional field states agree; Theorem 13.21 identifies the

law of the sequential collapses as Q_ξ. For the non-admissible case, item C4(d) of Appendix C.1

gives an example. (e) By (a), the readings in S are functions of q_k and φ(h_k) for k ∈ S and of the

p_l with Γ_{kl} ≠ 0 for some k ∈ S, that is, of pointers in S and in S⁻. In the product state, the

joint law of these commuting operators is fixed by the data listed. A classical source f adds

E_{ret}(h_k, f) to the k-th reading, as a pointer with a definite momentum would, and this vanishes

unless the support of f meets the causal past of O_k. Reading other pointers measures operators that

commute with the readings in S, and summing over their outcomes leaves the law of S unchanged. (f)

By Lemma 13.30(b), almost surely S⁻ is finite for every finite set S of centers. Given the

configuration, the law of the readings in S is the same for every finite configuration containing S

∪ S⁻, by (e), because the further pointers have regions that do not meet the causal past of the

regions in S. For S ⊆ S′, S⁻ ⊆ S′⁻, so the marginal on S of the law for S′ is the law for S. There

are countably many centers, so the Kolmogorov extension theorem gives a unique law on the readings

with these marginals. It depends measurably on the configuration, because the characteristic

functions of part (b) depend continuously on the centers in a quasi-free state. (g) By (a), the

coupled propagator may be computed slab by slab along T, and within a slab the source involves only

the pointers whose regions meet that slab. Each pointer is read after its coupling has ended, so by

(a) the readings and conditional states are those of the complete coupled dynamics. For finitely

many centers, the field together with finitely many pointers has a density operator conditioned on

the realized readings, and the next increment, namely propagation through the next slab, preparation

of the pointers whose regions begin there, and reading of those whose regions end there, depends

only on it. For the Poisson centers of Candidate extension 13.27, the centers whose regions begin in

a new slab are those with T(x) − τ in it, and they can be drawn from that region alone (Theorem

13.21(e)). On a spatially closed FLRW spacetime, the centers with T(x) − τ below a given value lie

in a set of finite four-volume, because the level sets are compact, so there are finitely many of

them almost surely. □



Because the pointers have no Hamiltonian, their coupling densities at spacelike-separated points

commute, as for the gapless detectors of §13.6, and part (e) holds without any rule for ordering

overlapping couplings. Pointers with internal dynamics would require a separate analysis (compare de

Ramón, Papageorgiou & Martín-Martínez 2021). In the numerical checks (Appendix C.1, item C4), the

sums that give the phase of the time-ordered coupling agree exactly along two foliations of relative

rapidity 0.6 and approach Γ as the grid is refined, with largest deviations 2.8 × 10⁻² and 9.0 ×

10⁻³ at 32 and 64 nodes per axis. Explicit pointer computations reproduce the characteristic

function of part (b) to 7.3 × 10⁻¹⁴ and the unread channel of part (c) to 1.7 × 10⁻¹⁴. For a pair of

regions in which one meets the causal future of the other but not conversely, the pointer law equals

that of sequential collapse in causal order to 1.8 × 10⁻¹³. For the overlapping pair of item C3(e),

the pointer law differs from the law of collapses in center-time order: the variances of the two

readings are larger by 0.0011 and 0.0537.



Statistics and definite outcomes. Proposition 13.31 derives the statistics of the readings from

local coupling densities. It does not derive that the readings have definite values. The coupled

propagator U is unitary and selects no outcome: it produces an entangled state of the field and the

pointers in which every reading allowed by the Born-rule density is represented. A spontaneous-

collapse reading of the construction therefore needs, in addition, a primitive single-outcome

postulate for the pointers.



    (R) *Reading postulate.* When the coupling of a pointer ends, a reading event occurs. Its value

    y has the Born-rule probability density of q_k in the present state of the field and the

    pointers, conditioned on the readings already made, and the event replaces that state by the

    normalized conditional state, given y, of the field and the other pointers, together with the

    record y.



The state after a reading can be stated exactly. Write the present state as a density operator ρ on

L²(ℝ) ⊗ H_r = L²(ℝ, H_r), where L²(ℝ) carries the pointer being read in its position representation

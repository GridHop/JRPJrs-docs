# Branching Cosmic-Time Generative Presentism (BCTGP) — Explained

Part 67 of 74 (1,799 words)

few percent: 51.4 kpc ≈ 168,000 light-years is the commonly cited value for the supernova

(Panagia 1999), while the most precise distance to the Large Magellanic Cloud, 49.59 kpc

(Pietrzyński et al. 2019), corresponds to about 162,000 light-years. None of the argument turns on

which value is correct.



The placement is also robust, which is its main operational payoff. Earth’s peculiar velocity

relative to the CMB is about 370 km/s, so the CMB-frame σ-assignment and the naive light-travel-time

subtraction differ by at most about 200 years out of 168,000. The everyday answer is nearly right,

and it is nearly right because we are nearly comoving — itself a fact about the matter frame to

which CTGP points, not a coincidence.



It follows, to the extent supported, that the relevant σ-stage was co-present with a stage of

terrestrial history falling well within the span of anatomically modern humans in Africa. This is

co-presence — equality of σ — and carries no implication of shared proper time, shared rate,

synchronization, or coordination of any kind. The two regions exchanged nothing. They shared a

generative stage.



E.6 Against Retrofitting

~~~~~~~~~~~~~~~~~~~~~~~~



The generated domain does not acquire earlier structure retroactively upon inspection. The 1987

detection was constrained by conditions at the source stage, whose consequences propagated through

an unbroken chain of lawful transformations, with no point at which the chain could have been

inserted after the fact. The present inherited the causal consequences of the past; it did not

author them.



E.7 What SN1987A Bears On

~~~~~~~~~~~~~~~~~~~~~~~~~



Claim                                        | Does SN1987A bear on it?

---------------------------------------------+------------------------------------------------------

“Only the local now is real”                 | Yes. A reconstructible distant event with a

                                             | determinate σ-placement is incompatible with a purely

                                             | local-bubble ontology.



“There was no co-present distant state”      | Yes — by entailment (§E.5.1), not by measurement.



“Distant events do not exist until observed” | Yes, but the target is not a position seriously held;

                                             | low value.



“Time cannot be compared across space”       | Partially. The comparison is reconstructible and

                                             | cross-validating given a foliation; the case cannot

                                             | select the foliation.



“The block universe is false”                | No. Nothing here discriminates between CTGP and

                                             | eternalism.



Table E.2. The bearing of SN1987A on claims about time and co-presence.



E.8 Summary

~~~~~~~~~~~



Supernova 1987A was a generative event at a definite stage of the universe’s causal unfolding, not a

fact constituted by its detection. It emitted multiple messengers according to local physics at that

stage; those messengers propagated as present-state configurations through every intervening stage,

at a different place at each stage and moving at each (§E.2.1); and their present organization is

structured enough that the source stage can be reconstructed from it, consistently across

independent channels. That a co-present terrestrial stage existed follows from the event being

generated at all. Which terrestrial stage it was follows from the cosmological-time foliation —

which the universe’s own geometry, shaped by its matter distribution, supplies; the supernova does

not.



The past is gone. Its consequences are here, organized well enough to read — and the reading is

nearly independent of reference frame, because we are nearly comoving.



The universe is neither a block of equally real moments nor a fog of observation-constituted facts.

SN1987A is consistent with that picture and illustrates the record mechanism vividly; it does not

establish it, and it does not need to. Presenting an illustration as decisive evidence would invite

the objection that the framework reads its own ontology into evidence that does not select for it.

Stated as entailment plus foliation, the argument is less rhetorically striking and considerably

harder to dislodge.



----------------------------------------------------------------------------------------------------

Appendix QA. Frame-Relative Forms in the Ring Model

----------------------------------------------------------------------------------------------------



Frame coordinates: frame A uses (x, y) = (b−a, c−a); frame B uses (u, v) = (a−b, c−b); frame C uses

(p, q) = (a−c, b−c).



Invariant operator   | Frame A form        | Frame B form        | Frame C form

---------------------+---------------------+---------------------+--------------------

P_{AB}(r): b − a = r | x = r               | u = −r              | q − p = r

P_{AC}(r): c − a = r | y = r               | v − u = r           | p = −r

P_{BC}(r): c − b = r | y − x = r           | v = r               | q = −r

S_A (shift A by +1)  | (x, y) → (x−1, y−1) | u → u+1             | p → p+1

S_B (shift B by +1)  | x → x+1             | (u, v) → (u−1, v−1) | q → q+1

S_C (shift C by +1)  | y → y+1             | v → v+1             | (p, q) → (p−1, q−1)



Table QA.1. Frame-relative forms of the invariant operators used in the model. Each row is a single

invariant operator; the three entries are its conjugates under the frame changes of §6.2.



Frame changes: V_{A→B}|x, y⟩ = |−x, y−x⟩; V_{B→C}|u, v⟩ = |u−v, −v⟩; V_{A→C}|x, y⟩ = |−y, x−y⟩; and

V_{B→A} = V_{A→B}^{−1} maps |u, v⟩ to |−u, v−u⟩.



----------------------------------------------------------------------------------------------------

Appendix QB. Verification Script and Output

----------------------------------------------------------------------------------------------------



The following Python script builds the model of Part VII in the kinematical space, constructs the

reduction maps for all three frames, and performs the checks of Table 1. Each frame reduction is

represented by its inverse embedding J_F = R_F^{−1}, so that R_F = J_F† on H_{phys}. Items 1–8

concern the discrete-stage model, item 9 the continuous-time model of §9, item 10 generic-parameter

non-injectivity (§8.3), item 11 strong non-supervenience (Proposition 4.12), item 12 the two

constructions of Proposition 11.4 for the history-dependent law of Example 11.3, item 13 the forward

representation of future conditioning (Proposition 11.1), item 14 realized-history consistency for

causally local instruments (Theorem 13.4) and consistency of the laws on nested order ideals

(Proposition 13.7), item 15 the equal-ensemble, different-history example (Proposition 13.2), item

16 the imperfect clocks of Proposition 14.2, with the clock probabilities computed exactly from the

32-site propagator and compared with the infinite-lattice Bessel expressions, item 17 the three-

region test of Theorem 13.9 and Example 13.10, and item 18 the same test with a Gaussian field

collapse at C (Proposition 13.12, Corollary 13.14).



Reproducibility. The script requires Python 3 with NumPy and SciPy; the output below was produced

with Python 3.13.16, NumPy 2.5.3, and SciPy 1.18.1. Random numbers come from NumPy’s default

generator, with seed 7 for the initial state and for the present state used in item 11, seeds

1000–1199 for the 200 trajectories of item 9, and seed 2026 for the random instruments, initial

state, and density operator of items 14 and 15. Parameters: N = 5, λ = 0.6, s = 0.8 (s = 0 and J = 0

in items 6 and 12b), pair weights (1/2, 1/4, 1/4) for the second instrument of item 12, J = 0.7,

g = 0.9, τ = 0.5, Λ = 1.2, T = 5, with ħ = 1. Item 14 uses six qubits and eight random two-outcome

instruments arranged as a three-layer brickwork of nearest-neighbor slots; item 16 uses a ring of 32

clock sites with θ = 0.9; item 17 uses two oscillator modes in the vacuum, φ(f_A) = q_1,

φ(f_C) = p_1 + q_2, φ(f_B) = p_2, with λ_A = 0.9, λ_C = 0.8, λ_B = 0.7, kick α = 1.5, and Fock

cutoffs of 40 and 50 quanta per mode; item 18 uses the same realization with σ = 0.6, hit

probabilities 1 and 0.4, cutoff 40, and the outcome integral evaluated on a grid of step 0.02 over

[−10, 10]. Particles are indexed 0, 1, 2 for A, B, C, and an event (i, j, d) in the output is a

flash on the pair (i, j) centered at separation d. Analytical results are proved in the text; the

script checks them numerically to double-precision tolerance.



# Numerical checks for the Z_N three-particle QRF model with

# flash-type stochastic collapse (companion to Parts V–X of

# "Branching Cosmic-Time Generative Presentism").

import itertools

import numpy as np

from scipy.linalg import expm



N = 5                      # sites on the ring Z_N

lam = 0.6                  # hit probability per stage

s = 0.8                    # flash width (in lattice units)

Jhop, g, tau = 0.7, 0.9, 0.5

rng = np.random.default_rng(7)



def idx(a, b, c): return ((a % N) * N + (b % N)) * N + (c % N)

def ridx(x, y): return (x % N) * N + (y % N)

D, d2 = N**3, N**2



# global translation U_g and projector onto the invariant (physical) sector

def U(gg):

    M = np.zeros((D, D))

    for a, b, c in itertools.product(range(N), repeat=3):

        M[idx(a+gg, b+gg, c+gg), idx(a, b, c)] = 1

    return M

Pi = sum(U(gg) for gg in range(N)) / N



# embeddings J_F : reduced space of frame F -> physical sector (J_F = R_F^{-1})

def J(frame):

    M = np.zeros((D, d2))

    for f in range(N):

        for x, y in itertools.product(range(N), repeat=2):

            if frame == 'A': k = idx(f, f+x, f+y)      # (x_B, x_C) rel. to A

            if frame == 'B': k = idx(f+x, f, f+y)      # (x_A, x_C) rel. to B

            if frame == 'C': k = idx(f+x, f+y, f)      # (x_A, x_B) rel. to C

            M[k, ridx(x, y)] += 1/np.sqrt(N)

    return M

JA, JB, JC = J('A'), J('B'), J('C')

for M in (JA, JB, JC):

    assert np.allclose(M.T @ M, np.eye(d2)) and np.allclose(M @ M.T, Pi)

V_AB, V_BC, V_AC = JB.T @ JA, JC.T @ JB, JC.T @ JA

perm = np.zeros((d2, d2))

for x, y in itertools.product(range(N), repeat=2):

    perm[ridx(-x, y-x), ridx(x, y)] = 1

print("1. reductions unitary; V_AB = explicit permutation:", np.allclose(V_AB, perm))

print("   groupoid law V_BC V_AB = V_AC:", np.allclose(V_BC @ V_AB, V_AC))



# invariant generators: hopping + relational potential, and relational flashes

def shift(i):

    M = np.zeros((D, D))

    for a, b, c in itertools.product(range(N), repeat=3):

        t = [a, b, c]; t2 = list(t); t2[i] += 1

        M[idx(*t2), idx(*t)] = 1

    return M

def P(i, j, r):            # projector onto x_j - x_i = r (mod N)

    M = np.zeros((D, D))

    for t in itertools.product(range(N), repeat=3):

        if (t[j]-t[i]) % N == r % N: M[idx(*t), idx(*t)] = 1

    return M

pairs = [(0, 1), (0, 2), (1, 2)]                       # (A,B), (A,C), (B,C)

H = sum(-Jhop*(shift(i)+shift(i).T) for i in range(3)) \

    + sum(g*np.cos(2*np.pi*r/N)*P(i, j, r) for (i, j) in pairs for r in range(N))

W = expm(-1j*tau*H)

def wfun(r, width):

    dist = np.minimum(r % N, (-r) % N)

    return np.exp(-dist**2/(2*width**2)) if width > 0 else (dist == 0)*1.0

def kraus(width, lam_=lam):

    ws = np.array([wfun(r, width) for r in range(N)]); ws = ws/ws.sum()

    F = {'none': np.sqrt(1-lam_)*np.eye(D)}

    for (i, j) in pairs:

        for dd in range(N):

            F[(i, j, dd)] = np.sqrt(lam_/3)*sum(np.sqrt(ws[(r-dd) % N])*P(i, j, r)

                                                for r in range(N))

    return F

F = kraus(s)

comp = sum(K.conj().T @ K for K in F.values())

inv = all(np.allclose(U(1) @ K, K @ U(1)) for K in list(F.values()) + [W])

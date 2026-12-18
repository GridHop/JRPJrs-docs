# Branching Cosmic-Time Generative Presentism (BCTGP) — Explained

Part 67 of 70 (1,798 words)

      | E²/(4σ_1²); distance between the | to 6.8 × 10⁻¹⁵                    |

      | two orders; unread channels in   |                                   |

      | either order give the same state |                                   |



C3(f) | Non-admissible configurations    | laws differ in 234 of 300         | Prop. 13.23

      | ordered by center time in two    |                                   |

      | frames                           |                                   |



C3(g) | Center-time order is a linear    | 300 of 300                        | Lemma 13.26(b)

      | extension of the causal order,   |                                   |

      | 300 admissible configurations    |                                   |



C3(h) | Time-ordered collapses, non-     | at most 1.6 × 10⁻¹⁵; Lüders shift | Prop. 13.28(c)

      | admissible Sorkin-type           | 8.1 × 10⁻⁴                        |

      | configuration: target law with   |                                   |

      | and without a causally separated |                                   |

      | kick, collapse, or Lüders        |                                   |

      | instrument; Lüders negative      |                                   |

      | control                          |                                   |



C4(a) | Gapless pointers: E = Γ − Γᵀ;    | exact; 0 between foliations; 9.0  | Prop. 13.31(a)

      | phase of the time-ordered        | × 10⁻³ at 64 nodes per axis       |

      | coupling along two foliations,   |                                   |

      | and its approach to Γ            |                                   |



C4(b) | Explicit pointers, overlapping   | 7.3 × 10⁻¹⁴; 2.0 × 10⁻¹³          | Prop. 13.31(b)

      | pair: characteristic function vs |                                   |

      | closed form, with and without    |                                   |

      | the pre-chirp                    |                                   |



C4(c) | Unread field channel vs two      | 1.7 × 10⁻¹⁴                       | Prop. 13.31(c)

      | unread Gaussian collapses        |                                   |



C4(d) | One-way pair: pointers vs        | 1.8 × 10⁻¹³; variances differ by  | Prop. 13.31(d)

      | sequential collapse in causal    | 0.0011 and 0.0537                 |

      | order; overlapping pair:         |                                   |

      | pointers vs collapses in center- |                                   |

      | time order                       |                                   |



C.2   | Record keyed to A: P_{phys} =    | 12 digits                         | Prop. 14.5(c)

      | P_A = P_B at late readings       |                                   |



C.2   | One interaction per clock:       | 12 digits                         | Prop. 14.5(d)

      | record law = mixture of the      |                                   |

      | definite orders                  |                                   |



C.2   | Offset-coherent observable: P(+) | 12 digits; 0.5                    | Prop. 14.5(e)

      | = (1 + Re⟨W_{1ψ}, W_{2ψ}⟩)/2 in  |                                   |

      | all three descriptions;          |                                   |

      | incoherent mixture of offsets    |                                   |



Table QC.1. Checks of §§13.8–13.11 (script C.1) and §14.5 (script C.2), with the result each

instantiates.



Two analytical ingredients of the scripts should be stated. First, for a quasi-free state with

vanishing one-point function, the characteristic function of the outcomes of Gaussian collapses

applied in a given order follows from the identity ∫ e^{isy} K_y W(g) K_y dy = exp(−E(g, h)²/(8σ²) −

s²σ²/2) W(g + sh), applied from the last collapse to the first. The outcomes are then jointly

Gaussian with covariance



        C = Σ + diag(σ_m²) + Σ_m e_m e_mᵀ / (4σ_m²),



where Σ is the covariance of the smeared fields in the state, and (e_m)_{m′} = E(h_{m′}, h_m) if

collapse m′ follows collapse m in the order and 0 otherwise. When the order is a linear extension of

an admissible configuration, every nonzero entry of e_m belongs to a collapse in the causal future

of collapse m, so C does not depend on the linear extension; items C3(c) and C3(d) test this formula

against direct computation. Second, for a massless field in 1 + 1 dimensions the causal propagator

is E(t, x) = −(sgn u + sgn v)/4 in light-cone coordinates u = t − x and v = t + x, up to an overall

sign convention. For smearings that are products β(u)β(v) supported in causal diamonds, E(h_i, h_j)

therefore reduces to one-dimensional integrals. It equals zero exactly when the diamonds are

causally separated. Third, for the gapless pointers of Proposition 13.31, the retarded part of the

propagator is E_{ret}(t, x) = −θ(u)θ(v)/2, so Γ_{kl} also reduces to products of one-dimensional

integrals, and in a one-mode realization the field vector exp(−i Σ_k p_k φ(h_k))|0⟩ produced from

the vacuum at given pointer momenta is a coherent state. The script uses this to compute the joint

state of the field and the pointers on a grid of pointer momenta. The sums of item C4(a) place the

smearings on Gauss–Legendre nodes and add E over the pairs of nodes ordered by each foliation.



Reproducibility. The software is that of Appendix B: Python 3.13.16, NumPy 2.5.3, and SciPy 1.18.1.

Script C.1 runs in about four minutes, most of it in item C3(h), and script C.2 in about 5 seconds.

Seeds are 31 and 32 for the random states of item C2, 2027 for the configurations of item C3, and 5

for the system states of script C.2. Item C1 uses two oscillator modes with Fock cutoff 24 per mode,

A = 0.6 q_1 − 0.3 q_2 + 0.2 p_1 + 0.5 p_2, σ = 0.8, an outcome grid of step 0.01, and 80-point

Gauss–Hermite quadrature for the kicks. Item C2(a) uses m = 1.7, ω = 1.3, V(Q) = ½mω²Q² + 0.2 Q⁴, σ

= 0.7, and cutoffs of 140 and 180 quanta. Item C2(b) uses the modes of C1 with the coupling matrix

((1.3, −0.4), (−0.4, 0.9)). Item C2(c) uses a periodic lattice of 48 sites with mass 0.6, σ = 0.9,

and a product smearing of half-widths 2.5 in time and 3 sites in space. Item C2(d) uses mass 1, σ =

0.9, and a boost of rapidity 0.5. Item C3 uses causal diamonds of half-size 0.5 with smearings

scaled by 4. The intensities are 6 in C3(a), 1.5 in C3(b) and C3(f), and 0.4 in C3(c), in square

boxes of side 4, 1 to 2.5, 2, and 4, and the three-collapse configurations of C3(d) are drawn

uniformly in a box of side 1.6. Item C3(h) uses diamonds with light-cone centers (u, v) = (0, 0),

(−0.525, 1.2), (−0.225, 1.05), and (−1.05, 2.3) for j, c1, c2, and y, smearings scaled by 8, widths

0.8, 0.9, and 1 for c1, c2, and y, a kick W(3 f_j), a Gaussian collapse of width 0.8, or the unsharp

Lüders instrument of Example 13.10 at j, a two-mode Fock realization in which φ(h_j) and φ(h_y) act

on different modes, with cutoffs of 36 and 44 quanta per mode, and, as the negative control, the

same Lüders instrument at c1. Item C4 uses the overlapping pair of C3(e) and a one-way pair with

centers (t, x) = (0, 0) and (1.2, 0.3), smearings scaled by 4, pointer widths 0.8 and 0.9, 81

momenta per pointer with spacing 0.12, the one-mode realization with cutoff 140, the foliations by t

and by cosh(0.6) t − sinh(0.6) x, and 32 and 64 Gauss–Legendre nodes per light-cone axis. The widths

σ are drawn uniformly from [0.5, 1.2] in C3(c) and fixed at 0.8, 0.9, and 1.0 in C3(d). Items C3(d)

and C3(e) use a one-mode Fock realization of the commutation data with cutoff 140 and outcome bins

with edges −0.7, 0, and 0.7. Items C3(c) and C3(f) use quasi-free states with covariance ½|E| + 0.3.

In script C.2 the clocks are ideal, the grid step is 0.01, and the wave packets in the offset are

smooth bumps of half-width 0.25. Case 3 of script C.2 uses one system state in both offset packets.

Throughout, smooth bumps are exp(−1/(1 − z²)) on (−1, 1).



QC.1 Collapse Networks

~~~~~~~~~~~~~~~~~~~~~~



# Verification of the collapse results of Sections 13.8-13.10 (Appendix C.1).

# C1: random-kick form of the unread Gaussian collapse channel (Proposition 13.15).

# C2: energy-momentum cost of Gaussian collapse (Proposition 13.16).

# C3: Poisson-located Gaussian collapses on a massless field in 1+1 dimensions

#     (Theorem 13.21, Propositions 13.22 and 13.23, Lemma 13.26, Proposition 13.28).

# C4: the same collapses realized by gapless pointers coupled to the field (Proposition 13.31).

import numpy as np

from scipy.linalg import eigh, schur, expm

from scipy.special import erf



Phi = lambda z: 0.5 * (1 + erf(z / np.sqrt(2)))          # standard normal CDF

bump = lambda z: np.where(np.abs(z) < 1, np.exp(-1 / np.maximum(1 - z**2, 1e-300)), 0.0)



def ladder(nc):

    return np.diag(np.sqrt(np.arange(1, nc)), 1)



def modes(nc, m):

    """annihilation operators of m modes, each truncated at nc quanta"""

    a1, I = ladder(nc), np.eye(nc)

    out = []

    for k in range(m):

        A = np.array([[1.0]])

        for j in range(m):

            A = np.kron(A, a1 if j == k else I)

        out.append(A)

    return out



def dephase(rho, A, sig):

    """unread Gaussian collapse of A: multiplier exp(-(a - a')^2/(8 sig^2)) in A's eigenbasis"""

    w, V = eigh(A)

    M = np.exp(-(w[:, None] - w[None, :])**2 / (8 * sig**2))

    return V @ ((V.conj().T @ rho @ V) * M) @ V.conj().T



print('C1. Random-kick form of the unread Gaussian collapse channel')

nc, sig = 24, 0.8

a1, a2 = modes(nc, 2)

q = [(a + a.T) / np.sqrt(2) for a in (a1, a2)]

p = [1j * (a.T - a) / np.sqrt(2) for a in (a1, a2)]

A = 0.6 * q[0] - 0.3 * q[1] + 0.2 * p[0] + 0.5 * p[1]

w, V = eigh(A)

d = w[:, None] - w[None, :]

Mex = np.exp(-d**2 / (8 * sig**2))

dy = 0.01

ys = np.arange(w.min() - 8 * sig, w.max() + 8 * sig, dy)

kap = lambda y: (2 * np.pi * sig**2)**-0.25 * np.exp(-(w - y)**2 / (4 * sig**2))

Mk = sum(dy * np.outer(kap(y), kap(y)) for y in ys)

tq, wq = np.polynomial.hermite.hermgauss(80)

st = 1 / (2 * sig)                     # standard deviation of the kick parameter t

Mru = sum(wt * np.exp(-1j * np.sqrt(2) * st * tt * d) for tt, wt in zip(tq, wq))

Mru = Mru / np.sqrt(np.pi)

print('   Kraus integral over y vs exact multiplier:     max dev %.1e' % np.abs(Mk - Mex).max())

print('   Gaussian mixture of kicks vs exact multiplier: max dev %.1e' % np.abs(Mru - Mex).max())



print('C2. Energy-momentum cost')

# (a) one particle, position collapse, anharmonic potential; expected hbar^2/(8 m sig^2)

mass, om, g4, sig = 1.7, 1.3, 0.2, 0.7

for nc in (140, 180):

    a = ladder(nc + 8)

    Q = (a + a.T) / np.sqrt(2 * mass * om)

    P = 1j * np.sqrt(mass * om / 2) * (a.T - a)

    H = P @ P / (2 * mass) + 0.5 * mass * om**2 * Q @ Q + g4 * np.linalg.matrix_power(Q, 4)

    H, Qt = H[:nc, :nc], Q[:nc, :nc]

    e0, U0 = eigh(H)

    rng = np.random.default_rng(31)

    c = rng.normal(size=8) + 1j * rng.normal(size=8)

    psi = np.zeros(nc, complex)

    psi[:8] = c / np.linalg.norm(c)

    dE = []

    for vec in (U0[:, 0], psi):

        rho = np.outer(vec, vec.conj())

        dE.append(np.trace(dephase(rho, Qt, sig) @ H).real - np.trace(rho @ H).real)

    print('   (a) cutoff %d: ground %.12f, random %.12f; 1/(8 m sig^2) = %.12f'

          % (nc, dE[0], dE[1], 1 / (8 * mass * sig**2)))

# (b) two coupled modes, A linear in (q, p), H quadratic: (|a|^2 + b.K.b)/(8 sig^2)

nc, sig = 24, 0.8

Kc = np.array([[1.3, -0.4], [-0.4, 0.9]])

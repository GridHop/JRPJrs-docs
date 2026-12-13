# Branching Cosmic-Time Generative Presentism (BCTGP) — Explained

Part 69 of 69 (384 words)

Ds, chi = packets([-1.6, 1.6], 0.25, [psi0, psi0])

UD = [propagate(lambda s, D=D: g1(s) * V1 + g2(s - D) * V2) for D in Ds]

fplus = bump((Ds + 1.6) / 0.25) + bump((Ds - 1.6) / 0.25)

fplus = fplus / np.sqrt(np.sum(fplus**2) * ds)                # coherent superposition of offsets

amp_phys = sum(fp * (U[at(sstar)] @ c) for fp, U, c in zip(fplus, UD, chi)) * ds

amp_A = sum(fp * (U[at(4.0)] @ c) for fp, U, c in zip(fplus, UD, chi)) * ds

amp_B = sum(fp * (U[at(taup + D)] @ c) for fp, U, D, c in zip(fplus, UD, Ds, chi)) * ds

W1, W2 = G1 @ G2, G2 @ G1                       # offset -1.6: record first; +1.6: rotation first

pred = 0.5 * (1 + np.vdot(W1 @ psi0, W2 @ psi0).real)

mix = 0.0

for sgn in (-1, 1):                             # incoherent mixture of the two offsets

    sel = np.sign(Ds) == sgn

    ch = chi * sel[:, None] / np.sqrt(np.sum(np.abs(chi[sel])**2) * ds)

    a_ = sum(fp * (U[at(sstar)] @ c) for fp, U, c in zip(fplus, UD, ch)) * ds

    mix += 0.5 * np.vdot(a_, a_).real

print('   P(+): clock-neutral %.12f, relative to A %.12f, relative to B %.12f'

      % (np.vdot(amp_phys, amp_phys).real, np.vdot(amp_A, amp_A).real, np.vdot(amp_B, amp_B).real))

print('   (1 + Re<W1 psi, W2 psi>)/2 = %.12f; incoherent mixture of offsets gives %.12f'

      % (pred, mix))



Output:



Case 1: one record written by an interaction keyed to clock A

   offsets Delta in [0.06, 1.64]; interaction in A-time [0, 1]

   P_phys = 0.139627690767   P_A(2.0) = 0.139627690767   P_A(4.0) = 0.139627690767

   P_B(0.94) = 0.139627690767   P_B(3.0) = 0.139627690767

   A-time: P_A(-0.5) = 0.000000, P_A(0.0) = 0.000000, P_A(0.5) = 0.153583, P_A(1.0) = 0.139628

   B-time: P_B(-1.0) = 0.021295, P_B(-0.4) = 0.032189, P_B(0.2) = 0.145553, P_B(0.6) = 0.144791

   O is a projector on the sector: max |O^2 - O| = 4.0e-15

Case 2: interaction 1 (keyed to A) rotates S; interaction 2 (keyed to B) records S

   P_phys = 0.706791827009   P_A(4.0) = 0.706791827009   P_B(4.68) = 0.706791827009

   definite orders: record first 0.868488 (weight 0.5000), rotation first 0.545095 (weight 0.5000)

   weighted mixture of the two definite orders = 0.706791827009

Case 3: the same interactions, an offset-coherent observable (H_S = 0)

   P(+): clock-neutral 0.926776695297, relative to A 0.926776695297, relative to B 0.926776695297

   (1 + Re<W1 psi, W2 psi>)/2 = 0.926776695297; incoherent mixture of offsets gives 0.500000000000

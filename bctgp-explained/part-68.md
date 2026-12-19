# Branching Cosmic-Time Generative Presentism (BCTGP) — Explained

Part 68 of 73 (1,791 words)

for hb in br1, br2:

    Fsecond = law(FA, FA_q)(hb[0])

    M = Fsecond[hb[1]] @ WA @ FA[hb[0]] @ WA

    psi0 = np.linalg.solve(M, Phi_c); psi0 /= np.linalg.norm(psi0)

    end, pr = run_law(psi0, hb, FA, FA_q, WA); starts.append((abs(np.vdot(end, Phi_c)), pr))

tv_a = 0.5*np.abs(next_law(Phi_c, br1[0], FA, FA_q, WA)

                  - next_law(Phi_c, br2[0], FA, FA_q, WA)).sum()

print(f"12a. finite width: both branches end at the same ray "

      f"(|<end|Phi>| = {starts[0][0]:.12f}, {starts[1][0]:.12f}),")

print(f"     probabilities {starts[0][1]:.2e}, {starts[1][1]:.2e}; "

      f"next-event total variation = {tv_a:.4f} (lambda/6 = {lam/6:.4f})")

# (b) sharp flashes, J = 0, one fixed initial state

Fs1 = {k: red(K, JA) for k, K in kraus(0).items()}

Fs2 = {k: red(K, JA) for k, K in kraus_q(0, (0.5, 0.25, 0.25)).items()}

w1, w2 = ((0, 1, 1), (0, 2, 3)), ((0, 2, 3), (0, 1, 1))

e1, p1 = run_law(phiA0, w1, Fs1, Fs2, Wd); e2, p2 = run_law(phiA0, w2, Fs1, Fs2, Wd)

tv_b = 0.5*np.abs(next_law(e1, w1[0], Fs1, Fs2, Wd) - next_law(e2, w2[0], Fs1, Fs2, Wd)).sum()

print(f"12b. sharp, fixed initial state: same present ray: "

      f"{np.isclose(abs(np.vdot(e1, e2)), 1.0)}; probabilities {p1:.3e}, {p2:.3e};")

print(f"     next-event total variation = {tv_b:.4f}")



# ---- 13. conditioning on a future event = forward Markov law with a Doob h-transform

E, nT = (1, 2, 0), 3

def h(psi, m):                                          # Pr(event E at stage nT | psi at m)

    if m == nT - 1: return np.linalg.norm(FA[E] @ (WA @ psi))**2

    tot = 0.0

    for k in F:

        v = FA[k] @ (WA @ psi); q = np.vdot(v, v).real

        if q > 1e-15: tot += q*h(v/np.sqrt(q), m+1)

    return tot

cond = {hh: v[0] for hh, v in dA.items() if hh[-1] == E}

Z = sum(cond.values()); cond = {hh: p_/Z for hh, p_ in cond.items()}

def doob(hist):

    psi, p_ = phiA0.copy(), 1.0

    for m, k in enumerate(hist):

        v = FA[k] @ (WA @ psi); q = np.vdot(v, v).real; nxt = v/np.sqrt(q)

        hn = (1.0 if k == E else 0.0) if m == nT-1 else h(nxt, m+1)

        p_ *= q*hn/h(psi, m); psi = nxt

    return p_

dmax = max(abs(doob(hh) - pc) for hh, pc in cond.items())

print(f"13. conditioned on {E} at stage {nT}: Doob forward kernel vs conditioned law, "

      f"max diff = {dmax:.1e}")



# ---- 14. realized-history consistency for causally local instruments (brickwork circuit)

rq = np.random.default_rng(2026)

nq = 6

slots = [(1, 0), (1, 2), (1, 4), (2, 1), (2, 3), (3, 0), (3, 2), (3, 4)]   # (layer, first qubit)

def qubits(x): return {slots[x][1], slots[x][1] + 1}

direct = {(x, y) for x in range(len(slots)) for y in range(len(slots))

          if slots[x][0] < slots[y][0] and qubits(x) & qubits(y)}

prec = set(direct)

while True:                                             # transitive closure

    new = {(a, d) for (a, b) in prec for (c, d) in prec if b == c} - prec

    if not new: break

    prec |= new

def rand_instr(r):                                      # random 2-outcome instrument, 2 qubits

    Z_ = r.normal(size=(8, 4)) + 1j*r.normal(size=(8, 4)); Q, _ = np.linalg.qr(Z_)

    return [Q[0:4, :], Q[4:8, :]]

def embed(K, q0, n=nq): return np.kron(np.kron(np.eye(2**q0), K), np.eye(2**(n - q0 - 2)))

instr = {x: rand_instr(rq) for x in range(len(slots))}

psi_c = rq.normal(size=2**nq) + 1j*rq.normal(size=2**nq); psi_c /= np.linalg.norm(psi_c)

def lin_ext(r):

    left, order = set(range(len(slots))), []

    while left:

        ready = [x for x in left if not any((y, x) in prec for y in left)]

        x = ready[r.integers(len(ready))]; order.append(x); left.remove(x)

    return tuple(order)

def joint(order, ins, where=None):

    where = where or {x: slots[x][1] for x in range(len(slots))}

    out = {}

    for outs in itertools.product((0, 1), repeat=len(slots)):

        v = psi_c.copy()

        for x in order: v = embed(ins[x][outs[x]], where[x]) @ v

        out[outs] = v

    return out

def all_ext(left, prefix):

    if not left: yield tuple(prefix); return

    for x in sorted(left):

        if not any((y, x) in prec for y in left):

            yield from all_ext(left - {x}, prefix + [x])

exts = set(all_ext(set(range(len(slots))), []))

ref = joint(next(iter(exts)), instr)

dp, ds = 0.0, 0.0

for e in exts:

    jj = joint(e, instr)

    for o in ref:

        pa, pb = np.vdot(ref[o], ref[o]).real, np.vdot(jj[o], jj[o]).real

        dp = max(dp, abs(pa - pb))

        if pa > 1e-12: ds = max(ds, 1 - abs(np.vdot(ref[o], jj[o]))/np.sqrt(pa*pb))

print(f"14. causally local instruments: all {len(exts)} foliations (linear extensions), "

      f"{len(ref)} outcome histories;")

print(f"    max |p - p'| = {dp:.1e}, max state deviation = {ds:.1e}")

# no-signaling: marginal at slot 3 is unchanged when instruments outside its causal past change

X = 3; past = {y for y in range(len(slots)) if (y, X) in prec} | {X}

def marg(ins):

    jj = joint(next(iter(exts)), ins); m = np.zeros(2)

    for o, v in jj.items(): m[o[X]] += np.vdot(v, v).real

    return m

m0 = marg(instr); worst = 0.0

for y in set(range(len(slots))) - past:

    ins2 = dict(instr); ins2[y] = rand_instr(rq); worst = max(worst, np.abs(marg(ins2) - m0).max())

print(f"    instruments changed outside the predecessor set of slot {X}: "

      f"max change = {worst:.1e}")

# consistency on nested order ideals: law on I computed from instruments in I alone

I_ideal = sorted(past)

devI = 0.0

full = joint(next(iter(exts)), instr)

for oI in itertools.product((0, 1), repeat=len(I_ideal)):

    v = psi_c.copy()

    for x, ax in zip(I_ideal, oI): v = embed(instr[x][ax], slots[x][1]) @ v

    pI = np.vdot(v, v).real

    pm = sum(np.vdot(w, w).real for o, w in full.items()

             if tuple(o[x] for x in I_ideal) == oI)

    devI = max(devI, abs(pI - pm))

print(f"    order ideal {I_ideal}: law from its own instruments vs marginal of full law, "

      f"max diff = {devI:.1e}")

# counterexample: two 'spacelike' slots acting on overlapping qubits

where_bad = {x: slots[x][1] for x in range(len(slots))}; where_bad[1] = 1   # slot 1 on (1,2)

o1 = (0, 1, 2, 3, 4, 5, 6, 7); o2 = (1, 0, 2, 3, 4, 5, 6, 7)

j1, j2 = joint(o1, instr, where_bad), joint(o2, instr, where_bad)

tvb = 0.5*sum(abs(np.vdot(j1[o], j1[o]).real - np.vdot(j2[o], j2[o]).real) for o in j1)

print(f"    non-commuting 'spacelike' pair: total variation between orders = {tvb:.3f}")



# ---- 15. equal ensembles, different realized-history measures (two unravellings)

plus = np.array([1, 1])/np.sqrt(2); minus = np.array([1, -1])/np.sqrt(2)

I1 = [np.diag([1, 0]), np.diag([0, 1])]

I2 = [np.eye(2)/np.sqrt(2), np.diag([1, -1])/np.sqrt(2)]

Xm = [np.outer(plus, plus), np.outer(minus, minus)]

rho = rq.normal(size=(2, 2)) + 1j*rq.normal(size=(2, 2))

rho = rho @ rho.conj().T; rho /= np.trace(rho)

ch = lambda I, r: sum(K @ r @ K.conj().T for K in I)

same_channel = np.allclose(ch(I1, rho), ch(I2, rho))

def jd(I):

    return np.array([[np.linalg.norm(M @ K @ plus)**2 for M in Xm] for K in I])

J1, J2 = jd(I1), jd(I2)

def mi(Jm):

    pa, pb = Jm.sum(1), Jm.sum(0)

    return sum(Jm[i, j]*np.log2(Jm[i, j]/(pa[i]*pb[j])) for i in range(2) for j in range(2)

               if Jm[i, j] > 1e-15)

print(f"15. same channel: {same_channel}; joint law of (first event, later X outcome):")

print(f"    {J1.round(3).tolist()} vs {J2.round(3).tolist()};")

print(f"    mutual information {mi(J1):.3f} vs {mi(J2):.3f} bits")



# ---- 16. imperfect quantum clocks: identity of events vs clock-relative timing

Mc, th = 32, 0.9

Sc = np.roll(np.eye(Mc), 1, axis=0)

Uc = Sc @ expm(-1j*th*(Sc + Sc.T))

step = np.abs(Uc[:, 0])**2                               # law of one recorded clock step

signed = [(m if m <= Mc//2 else m - Mc) for m in range(Mc)]

p_inv = sum(step[m] for m in range(Mc) if signed[m] < 0)

p_stall = step[0]

from scipy.special import jv

bes_inv = (1 - jv(0, 2*th)**2 - 2*jv(1, 2*th)**2)/2; bes_stall = jv(1, 2*th)**2

far = sum(step[m] for m in range(Mc) if abs(signed[m]) >= 8)

print(f"16. drifting quantum clock, exact on the 32-site ring (signed displacement in -15..16):")

print(f"    P(backward) = {p_inv:.9f}, P(no advance) = {p_stall:.9f};")

print(f"    infinite-lattice Bessel values {bes_inv:.9f}, {bes_stall:.9f}")

print(f"    max difference = {max(abs(p_inv-bes_inv), abs(p_stall-bes_stall)):.1e}; "

      f"P(|displacement| >= 8) = {far:.1e}")

per = [n % 2 for n in range(5)]

print(f"    period-2 counter readings at stages 0-4: {per};")

print("    superposed counter: reading at stage n is n or n+4, each with probability 0.5")



# ---- 17. gapless detectors on a free field: three-region (Sorkin-type) signaling test

# two-mode realization of the commutation pattern E_AB = 0, E_AC = E_CB = 1:

# phi_A = q1, phi_C = p1 + q2, phi_B = p2; vacuum state; Fock cutoff nc per mode

def sorkin(nc, lamA=0.9, lamC=0.8, lamB=0.7, kick=1.5):

    am = np.diag(np.sqrt(np.arange(1, nc)), 1); I_ = np.eye(nc)

    qm = (am + am.T)/np.sqrt(2); pm = 1j*(am.T - am)/np.sqrt(2)

    phA, phC, phB = np.kron(qm, I_), np.kron(pm, I_) + np.kron(I_, qm), np.kron(I_, pm)

    v0 = np.zeros(nc*nc, complex); v0[0] = 1

    def fn(Hm, f):

        w, V = np.linalg.eigh(Hm); return (V * f(w)) @ V.conj().T

    det = lambda ph, l: [fn(ph, lambda x: np.cos(l*x)), 1j*fn(ph, lambda x: np.sin(l*x))]

    gg = lambda x: 0.5*(1 + np.tanh(2*x))

    lud = lambda ph: [fn(ph, lambda x: np.sqrt(gg(x))), fn(ph, lambda x: np.sqrt(1 - gg(x)))]

    def bob(KA, KC, KB):

        pb = 0.0

        for Ka in KA:

            va = Ka @ v0

            for Kc in KC: pb += np.linalg.norm(KB[1] @ (Kc @ va))**2

        return pb

    KB = det(phB, lamB); Id = [np.eye(nc*nc)]; kA = [fn(phA, lambda x: np.exp(1j*kick*x))]

    out = {}

    for nm, KC in (('gapless', det(phC, lamC)), ('luders', lud(phC))):

        base = bob(Id, KC, KB)

        out[nm] = (base, bob(det(phA, lamA), KC, KB) - base, bob(kA, KC, KB) - base)

    return out

s40, s50 = sorkin(40), sorkin(50)

ana = 0.5 - 0.5*np.cos(2*0.7*0.8)*np.exp(-0.7**2)

print(f"17. three-region test, Bob's P(b=1) and its shift under Alice's detector / kick:")

print(f"    gapless Charlie: P = {s50['gapless'][0]:.10f} (analytic {ana:.10f}); shifts "

      f"{s50['gapless'][1]:.1e}, {s50['gapless'][2]:.1e}")

print(f"    unsharp Lueders Charlie: P = {s50['luders'][0]:.6f}; shifts "

      f"{s50['luders'][1]:.6f}, {s50['luders'][2]:.6f}")

print(f"    cutoff 40 vs 50: max change = "

      f"{max(abs(s40[k][i] - s50[k][i]) for k in s40 for i in range(3)):.1e}")



# ---- 18. Gaussian collapse of a smeared field at C (Weyl-diagonal): same three-region test

def gauss_test(nc=40, lamA=0.9, lamB=0.7, kick=1.5, sig=0.6, p_hit=1.0, dy=0.02):

    am = np.diag(np.sqrt(np.arange(1, nc)), 1); I_ = np.eye(nc)

    qm = (am + am.T)/np.sqrt(2); pm = 1j*(am.T - am)/np.sqrt(2)

    phA, phC, phB = np.kron(qm, I_), np.kron(pm, I_) + np.kron(I_, qm), np.kron(I_, pm)

    v0 = np.zeros(nc*nc, complex); v0[0] = 1

    def fn(Hm, f):

        w, V = np.linalg.eigh(Hm); return (V * f(w)) @ V.conj().T

    wC, VC = np.linalg.eigh(phC); ys = np.arange(-10, 10 + dy/2, dy)

    KB1 = 1j*fn(phB, lambda x: np.sin(lamB*x))

    def bob(KA):

        pb = 0.0

        for Ka in KA:

            w = VC.conj().T @ (Ka @ v0)

            if p_hit < 1: pb += (1 - p_hit)*np.linalg.norm(KB1 @ (VC @ w))**2

            for y in ys:

                k = (2*np.pi*sig**2)**-0.25*np.exp(-(wC - y)**2/(4*sig**2))

                pb += p_hit*dy*np.linalg.norm(KB1 @ (VC @ (k*w)))**2

        return pb

    detA = [fn(phA, lambda x: np.cos(lamA*x)), 1j*fn(phA, lambda x: np.sin(lamA*x))]

    base = bob([np.eye(nc*nc)])

    ana = 0.5 - 0.5*np.exp(-lamB**2)*((1 - p_hit) + p_hit*np.exp(-lamB**2/(2*sig**2)))

    shifts = (bob(detA) - base, bob([fn(phA, lambda x: np.exp(1j*kick*x))]) - base)

    return base, ana, shifts

for ph in (1.0, 0.4):

    b_, a_, sh = gauss_test(p_hit=ph)

    print(f"18. Gaussian collapse at C (hit probability {ph}): P = {b_:.10f} "

          f"(analytic {a_:.10f});")

    print(f"    shifts under Alice's detector / kick: {sh[0]:.1e}, {sh[1]:.1e}")

import sys, scipy

print(f"Environment: Python {sys.version.split()[0]}, NumPy {np.__version__}, "

      f"SciPy {scipy.__version__}")

print("Seeds: 7 (initial state; present state of item 11); 1000-1199 (item 9); "

      "2026 (items 14-15)")



Output:



1. reductions unitary; V_AB = explicit permutation: True

   groupoid law V_BC V_AB = V_AC: True

2. instrument complete: True | all generators G-invariant: True

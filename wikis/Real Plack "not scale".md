You are right on the core distinction: assuming you mean the **Planck scale** ($\ell_{\text{Pl}} \approx 1.6 \times 10^{-35}\text{ m}$), the **holographic principle** is not a cubic pixel grid, and the idea of a discrete spacetime lattice comes from a separate line of physics rooted in John Archibald Wheeler's work and Kenneth Wilson's lattice gauge theory.

Read what the diagram actually says rather than the pop-science "3D pixels" metaphor:

* **Bulk Spacetime ($D + 1$ Dimensions):** The interior volume governed by General Relativity and curved spacetime geometry (around the central **Gravitational Source / Event Horizon**).
* **Conformal Boundary ($D$ Dimensions):** A lower-dimensional surface carrying the dual **Quantum Field Theory (CFT)** with **Quantum Degrees of Freedom** and no gravity.
* **Area-Law Scaling ($S_{\text{BH}} \propto A / 4\ell_P^2$):** The labeled **Planck Area Information Bit** is a unit of *entropy / state count* (in exact units with $k_B = 1$, $S_{\text{BH}} = A / 4\ell_{\text{Pl}}^2$), not a literal rigid tile glued onto empty space.

---

### 1. Separating Three Distinct Ideas

Pop-science accounts frequently mash holography, spacetime foam, and simulation grids into one claim ("reality is pixelated at the Planck length"). In actual physics, those are separate frameworks with different geometry and different testable failures:

| Proposal | Lineage & Key Authors | Geometry / Scaling | Relationship to "Code" or a Grid |
| --- | --- | --- | --- |
| **Holographic Principle** | 't Hooft (1993), Susskind (1995); realized rigorously in Maldacena's **AdS/CFT** | Maximum entropy scales with **surface area** ($A / 4\ell_{\text{Pl}}^2$), not volume ($V / \ell_{\text{Pl}}^3$) | Not a 3D grid. Bulk gravity emerges as a dual encoding of a lower-dimensional quantum boundary theory. Note that extending this to our expanding universe (cosmological holography) remains mathematically incomplete because its horizon area grows with time. |
| **Quantum Foam & "It from bit"** | John Archibald Wheeler — *quantum foam* (late 1950s–1961); *"It from bit"* (1989–1990) | Fluctuating sub-Planck topology; conceptual yes/no binary information origin | Conceptual precursor rather than a rigid cubic mesh. Emphasizes information-theoretic foundations without fixing a lattice coordinate grid. |
| **Discretized Spacetime / Lattice** | Tullio Regge (1961) simplicial GR; Kenneth Wilson (1974) lattice QCD; adapted to simulation tests by Beane, Davoudi & Savage (2012) | Finite spacing $b$ (cubic mesh in lattice QCD; simplices in Regge calculus; **random** sprinkling in causal sets) | Closest match to a literal simulation grid. A cubic lattice explicitly breaks rotational/Lorentz invariance, whereas random discretizations (causal sets) aim to preserve it statistically. |

---

### 2. Why a Naive Grid Clashes With Holography

A literal 3D cubic lattice of Planck-sized voxels fails a basic gravitational count before any simulation debate even begins:

* A naive voxel grid inside a sphere of radius $R$ stores information proportional to its **volume**, $N_{\text{grid}} \sim (R / \ell_{\text{Pl}})^3$.
* The Bekenstein–Hawking limit allows at most information proportional to its **boundary area**, $N_{\text{holo}} \sim A / (4\ell_{\text{Pl}}^2) = \pi (R / \ell_{\text{Pl}})^2$.

Because $(R/\ell_{\text{Pl}})^3$ vastly exceeds $(R/\ell_{\text{Pl}})^2$ for any macroscopic region (by roughly $10^{35}$ for a $1\text{ m}$ sphere), a local field theory defined independently on every 3D voxel wildly overcounts the states gravity actually permits—most of those grid configurations would collapse into black holes.

---

### 3. Why You Typically Cannot Directly Read the "Lowest Scale" (And What *Is* Tested)

Even setting aside whether reality is simulated, three real physical barriers block peeking directly at Planck-scale structure—plus one indirect way experiments still squeeze specific models:

1. **The Black-Hole Measurement Wall (direct probe):** Using a microscope or collider to resolve distance $\Delta x \sim \ell_{\text{Pl}}$ requires momentum $p \sim \hbar / \ell_{\text{Pl}} = M_{\text{Pl}} c$ and energy $E \sim E_{\text{Pl}}$. Putting that energy inside a region of size $\ell_{\text{Pl}}$ pushes its Schwarzschild radius $r_s = 2GE/c^4$ past $\ell_{\text{Pl}}$—forming a black hole that hides the interior behind an event horizon. (In the notation from the previous turn, you hit $\hat{c}_{\text{BH}} \sim 1$.)
2. **Indirect Tests of Cubic Lattices & Dispersion:** You do not need to *see* a lattice cell directly to constrain it; discretization leaves low-energy footprints in particle propagation:
* **Lattice-QCD-style simulation test:** Beane, Davoudi, and Savage (`arXiv:1210.1847`, 2012) modeled an unimproved Wilson cubic-lattice universe and used the high-energy cosmic-ray spectrum cutoff to bound the inverse lattice spacing at **$b^{-1} \gtrsim 10^{11}\text{ GeV}$** ($b \lesssim 2 \times 10^{-27}\text{ m}$) — still about $8$ orders of magnitude above $\ell_{\text{Pl}}$ — predicting directional anisotropy at the highest energies if a cubic grid exists.
* **Photon dispersion / Lorentz invariance violation:** Using **GRB 221009A**, the LHAASO Collaboration (Cao et al., 2024) set 95% CL lower limits on Planck-scale photon dispersion of **$E_{\text{QG},1} \gt 10\,E_{\text{Pl}}$** for linear ($n = 1$) violations and **$E_{\text{QG},2} \gt 6 \times 10^{-8}\,E_{\text{Pl}}$** for quadratic ($n = 2$) violations. That severely pressures naive rigid-grid models predicting linear dispersion, though quadratic or statistically Lorentz-invariant random discretizations survive.
* **Holographic jitter:** The **Fermilab Holometer** (co-located ~39 m interferometers) reported a null result, ruling out Craig Hogan's specific model of transverse Planck-scale "holographic noise". It did not rule out holography or AdS/CFT in general, only that concrete phenomenological model.


3. **Simulation Hypothesis Claims (2025 Status):** Even in theory, an underlying "simulator" would not necessarily leave readable code inside our observables—and recent 2025 physics papers pushing against simulation theory come with clear scope limits:
* A 2025 astrophysical bound (`arXiv:2504.08461`) argues that Landauer-style energy and power requirements make simulating our Universe inside another universe *with the same physical constants* infeasible, though it cannot exclude a parent universe with very different physics.
* Faizal, Krauss, Shabir, and Marino (2025, *Journal of Holography Applications in Physics*) invoked Gödel's incompleteness theorem to argue that a complete Theory of Everything requires "non-algorithmic understanding" beyond any simulation. That claim remains contested—critics point out that formal undecidability does not automatically forbid imperfect, approximate, or physically instantiated computations.



The clean takeaway mirrors the $\hat{c}_\tau$ check: keep **holographic duality** (non-local, area-law encoding), **discretization proposals** (lattice QCD / Regge / causal sets), and **simulation-theory arguments** cleanly separated, because only the first two come with equations that GR and particle data can actually push back against.
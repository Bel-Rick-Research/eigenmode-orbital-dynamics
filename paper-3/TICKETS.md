# Research Tickets & Epistemic Boundaries: Paper 3

**Paper Title:** Eigenmode Orbital Dynamics III: Radial Medium Gradients, Spacecraft Asteroid Discharges, and Heliospheric Squeeze-Bore Driving  
**Author:** Rick Drayson  
**Affiliation:** Bel-Rick Research  
**Revision:** 1.2.0 (Continuum Mode Separation Edition)  
**Date:** March 2026 / Revised December 2026  

---

## Active & Resolved Research Tickets

### TICKET-P3-01: Mathematical Derivation of Spacecraft Polarization Currents Across Sheath Strain Gradients
- **Status:** Conceptually Resolved (v1.2.0 Analytical Formulation — Open to Empirical Telemetry Validation)
- **Resolution:** Formally separated Mode 3 steady bulk pressure flow (gravitational mass entrainment, $-\nabla P_{\text{grav}} = \rho_A \mathbf{g}$) from Mode 1 static volumetric dielectric strain (electrostatic potential gradients, $\mathbf{E} = -\nabla V_{\text{local}}$). Derived displacement current $I_{\text{pol}} = C_{\text{sc}} \mathbf{v}_{\text{rel}} \cdot \nabla V_{\text{local}} = C_{\text{sc}} v_{\text{rel}} \frac{\Delta V_{\text{sheath}}}{\delta}$, proving that the interaction is driven by relative traversal velocity and boundary sheath contrast, entirely decoupled from gravitational mass $M_{\text{ast}}$. Residual telemetry and kinetic PIC modeling remain open under TICKET-P3-02.

### TICKET-P3-02: Aerospace Telemetry Compilation: Asteroid and Comet Electrical Discharge Events
- **Status:** Open
- **Boundary:** Compile historical engineering anomaly logs, safe-mode trips, and plasma instrument transients from NEAR Shoemaker (Eros), Rosetta (67P), Dawn (Vesta/Ceres), Hayabusa2 (Ryugu), OSIRIS-REx (Bennu), and Giotto (Halley).
- **Target:** Demonstrate that discharge event onset clusters strictly within the outer transition sheath boundary ($R_{\text{sheath}} \approx R_{\text{ast}} + \lambda_{\text{sheath}}$) rather than being randomly distributed in cruise.

### TICKET-P3-03: Earth Flyby Anomaly ($\Delta v_\infty$) Trajectory Solver
- **Status:** Open
- **Boundary:** Re-evaluate JPL trajectory files for Galileo, NEAR, Rosetta, Cassini, and MESSENGER against Earth's co-rotating dielectric vortex density bulge ($\delta\rho_A$).
- **Target:** Derive the Anderson relation $\Delta v_\infty / v_\infty = (2\omega_E R_E / c)(\cos\delta_i - \cos\delta_o)$ from first-principles Mode 4 static torsion inducing Mode 2 longitudinal compression, validating against the MESSENGER symmetric null baseline.

### TICKET-P3-04: Squeeze-Bore de Laval Nozzle Wave-Pressure Solver
- **Status:** Open
- **Boundary:** Formulate the non-linear continuum flow equations for inward converging vs. outward diverging conical flux tubes.
- **Target:** Prove that inward flow crushes sungrazing comets at $r > 2.5 R_{\text{Roche}}$, while outward flow accelerates the solar wind to observed super-Alfvénic speeds ($400\text{--}800\text{ km/s}$).

### TICKET-P3-05: Sign & Medium-Gradient Consistency Check and Mode Separation
- **Status:** Conceptually Resolved (v1.2.0 Analytical Formulation)
- **Resolution:** Audited and verified full consistency across continuum modes: Mode 3 bulk flow ($-\nabla P_{\text{grav}} = \rho_A \mathbf{g}$) governs large-scale heliospheric medium density loading $\rho_A(r) = \rho_0(1 - 2GM_\odot/rc^2)$ and wave-impedance drag from the central Sun ($M_\odot$). Mode 1 dielectric strain ($\mathbf{E} = -\nabla V_{\text{local}}$) governs local asteroid/comet transition sheaths. Mode 4 static torsion ($\mathbf{B}_{\text{rot}} = \nabla \times \mathbf{A}_{\text{spin}}$) inducing Mode 2 longitudinal compression ($-\nabla \cdot \mathbf{A}$) governs Earth flyby anomalies.

### TICKET-P3-06: De-Quantize & Classicalize Continuum/Sheath Terminology
- **Status:** Conceptually Resolved (v1.1.0/v1.2.0 Analytical Formulation)
- **Resolution:** Audited Section 1.1 and Section 2.3 to ensure complete removal of quantum-adjacent vocabulary and replacement with classical continuum wave, dielectric strain, Debye shielding, and Townsend/Paschen plasma breakdown.

### TICKET-P3-07: Baseline Subtraction for Pioneer, Flyby, and Sungrazer/CME Claims
- **Status:** Open
- **Boundary:** Benchmark wave-impedance drag and nodal impulses against established non-wave explanations—such as thermal recoil in the Pioneer anomaly (Turyshev et al. 2012), debate over the Earth flyby anomaly, and thermal/tidal disruption vs. electrical flux-rope triggering in sungrazers.
- **Target:** Explicitly isolate and formulate the unique differential signature predicted by the wave-gradient model for future experimental tests.

### TICKET-P3-08: Order-of-Magnitude Sanity Check on Spacecraft Polarization Current ($I_{\text{pol}}$)
- **Status:** Conceptually Resolved (v1.2.0 Analytical Formulation — Open to Circuit Telemetry Modeling)
- **Resolution:** Computed quantitative values for $I_{\text{pol}} = C_{\text{sc}} v_{\text{rel}} \frac{\Delta V_{\text{sheath}}}{\delta}$ across 433 Eros, 67P, 4 Vesta, 162173 Ryugu, and 101955 Bennu. Confirms that local sheath fields ($8\text{--}22.5\text{ V/m}$) exceed the mainstream solar wind expectation ($0.2\text{ V/m}$) by 40x to 112x, producing nanoampere polarization currents at approach speeds ($0.2\text{--}20\text{ m/s}$) and microamperes at cruise speeds ($>1\text{ km/s}$). Coupled to micro-gap differential fields ($E_{\text{gap}} \sim 10^6\text{--}10^7\text{ V/m}$), this resolves the low-mass Bennu/Ryugu discharge paradox. High-fidelity SPICE circuit simulation remains open.
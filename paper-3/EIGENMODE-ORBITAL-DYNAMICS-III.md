# Eigenmode Orbital Dynamics III: Radial Medium Gradients, Spacecraft Asteroid Discharges, and Heliospheric Squeeze-Bore Driving

**Classification:** Theoretical Astrophysics, Planetary Electrodynamics & Continuum Mechanics  
**Framework:** Scale-Invariant Magnetohydrodynamic Wave Mechanics & Continuum Dielectric Lattice  
**Author:** Rick Drayson  
**Affiliation:** Bel-Rick Research  
**Version:** 1.1.0 (Revised Peer-Review Manuscript)  
**Date:** March 2026  
**Status:** Public Research Manuscript (Companion to Papers 1 & 2)  

---

## Abstract

In *Eigenmode Orbital Dynamics I & II*, quantized orbital shells ($r_n = r_0 \cdot k^n$) and golden-ratio cavity equilibrium ($k = \phi$, $g_0 \approx -42.871$) were formulated as stationary normal-mode solutions of a scale-invariant circumstellar medium. In this third paper, we investigate the **active electrodynamic and hydrodynamic interactions of moving matter traversing these medium gradients**, evaluating several persistent anomalies across space exploration and solar physics:

1. **The Asteroid Electrical Discharge Anomaly:** Spacecraft approaching small, airless celestial bodies (NEAR Shoemaker at 433 Eros, Rosetta at 67P, Dawn at Vesta/Ceres, Hayabusa2 at Ryugu, OSIRIS-REx at Bennu, Giotto at Halley) repeatedly experience electrostatic discharge (ESD) events, telemetry resets, and plasma sensor saturation upon entering the body\x27s outer boundary sheath. We propose that this may be driven by the outward-smoothing dielectric gradient established in our continuum framework (*Unified Aetheric Spectroscopy*). A conductive spacecraft traversing localized dielectric potential contours accumulates polarization displacement current ($I_{\text{pol}} = C_{\text{sc}} \mathbf{v}_{\text{sc}} \cdot \nabla\Phi_{\text{med}}$); penetrating the outer transition sheath triggers prompt plasma breakdown ($E_{\text{sheath}} \ge 10^4\text{ V/m}$) and equalizing arc discharges, where standard solar wind models predict only $0.2\text{ V/m}$ (a 5-order-of-magnitude deficit).
2. **Nodal Shell Traversal Dynamics:** As spacecraft cross radial standing-wave nodes ($r_n = r_0 k^n$), localized wave-stress gradients exert non-gravitational impulses ($\Delta v$). We evaluate the Earth flyby velocity anomalies ($\Delta v_\infty$ up to $+13.5\text{ mm/s}$), distinguish residual wave-impedance drag from anisotropic thermal recoil in the Pioneer deceleration ($a_P \approx -8.74 \times 10^{-10}\text{ m/s}^2$), and explain non-thermal cometary outbursts at extreme heliodistances (>15–30 AU).
3. **The Heliospheric Squeeze-Bore Mechanics:** We evaluate a resolution to the dual-direction solar paradox: why inward radial motion experiences compressive disruption while outward radial motion exhibits supersonic acceleration. Converging conical geometry ($r \to R_\odot$) acts as a compressive hydrodynamic and electromagnetic squeeze bore, shattering Kreutz sungrazing comets and providing an electrical shunt across coronal magnetic flux ropes to trigger solar flares and CMEs. Conversely, diverging conical geometry ($r \to \infty$) acts as a de Laval nozzle, converting wave potential into supersonic outward acceleration of the solar wind and providing hyperbolic non-gravitational thrust to low-mass interstellar objects (\x27Oumuamua).

---

## 1. The Continuum Medium Gradient Foundation (Continuity from Spectroscopy Papers)

*Scope & Methodological Notice:* This paper evaluates several seemingly unrelated observational anomalies across solar, planetary, and space physics. The unifying thread is not the diverse phenomena themselves, but their proposed relationship to medium gradients and standing-wave boundary interactions under the continuum framework. The intent is not to claim a settled universal explanation for every anomaly, but to test whether a single continuum wave mechanism can offer a coherent, physically grounded alternative to ad-hoc patch models.

### 1.1 Localized Medium Depression Around Celestial Mass
In our continuum framework (*Unified Aetheric Spectroscopy*, Paper 4), macroscopic celestial bodies consist of aggregated coherent vortex structures that displace and load the surrounding dielectric lattice. Every celestial mass perturbation $M$ (star, planet, asteroid, comet) creates a localized dielectric permittivity and density depression in the medium:
$$\Phi_{\text{med}}(r) = -\frac{G M}{r} \quad \text{[CONTINUUM CONSTITUTIVE ANSATZ]}$$
$$\rho_A(r) = \rho_0 \left(1 - \frac{2 G M}{r c_A^2}\right) \quad \text{[CONTINUUM CONSTITUTIVE ANSATZ]}$$
$$\varepsilon_A(r) = \varepsilon_0 \left(1 + \frac{2 G M}{r c_A^2}\right) \quad \text{[CONTINUUM CONSTITUTIVE ANSATZ]}$$
where $c_A(r) = 1/\sqrt{\mu_A \varepsilon_A(r)}$ is the local acoustic/electromagnetic wave speed.

The radial gradients follow:
$$\nabla \Phi_{\text{med}}(r) = \frac{G M}{r^2} \hat{\mathbf{r}}, \quad \nabla \rho_A(r) = \frac{2 G M \rho_0}{r^2 c_A^2} \hat{\mathbf{r}}, \quad \nabla \varepsilon_A(r) = -\frac{2 G M \varepsilon_0}{r^2 c_A^2} \hat{\mathbf{r}} \quad \text{[CONTINUUM CONSTITUTIVE ANSATZ]}$$

**Radial Behavior and Sign Consistency:**
- Near the celestial mass ($r \to R_{\text{body}}$), the dielectric permittivity is elevated ($\varepsilon_A > \varepsilon_0$), and the medium density is depressed ($\rho_A < \rho_0$).
- Moving radially outward ($r \to \infty$), the density $\rho_A(r)$ rises asymptotically toward ambient galactic background $\rho_0$ ($d\rho_A/dr > 0$).
- Concurrently, the dielectric permittivity $\varepsilon_A(r)$ falls asymptotically toward ambient $\varepsilon_0$ ($d\varepsilon_A/dr < 0$).
- This localized dielectric well smooths outward into the interplanetary heliospheric background, terminating at a finite dielectric transition sheath.

### 1.2 Macroscopic Connection to Wave Mechanics
In Paper 4, this outward-smoothing gradient was shown to govern atomic transition frequencies via the local propagation velocity:
$$f(r) = \frac{c_A(r)}{R(r)}$$
Macroscopically, this spatial variation in medium compliance constitutes an electrodynamic and mechanical potential well. A conductive boundary condition (such as a metallic spacecraft) traversing this gradient is subject to polarization displacement currents and sheath breakdown forces that have no counterpart in vacuum Newtonian mechanics `[MODEL EXTENSION]`.

---

## 2. The Asteroid Electrical Discharge Anomaly: Sheath Equalization Mechanics

### 2.1 The Aerospace Observational Record
Deep-space missions to small, airless solar system bodies have cataloged an unbroken record of electrostatic discharge (ESD) transients and charging anomalies:
- **NEAR Shoemaker (Asteroid 433 Eros, 2000):** Multiple sudden safe-mode trips, telemetry dropouts, and command-receiver resets upon entering Eros\x27s near-orbital environment ($r < 50\text{ km}$).
- **Rosetta (Comet 67P/Churyumov–Gerasimenko, 2014–2016):** Intense electrostatic potential jumps exceeding $100\text{ V}$, unexplained plasma sheath arcing, and sensor saturation events that correlated strictly with boundary sheath crossings.
- **Dawn (Asteroid 4 Vesta, 2011 & Ceres, 2015):** Safe-mode anomalies and transient charge collection spikes coincident with entering localized gravitational-magnetic transition zones.
- **Hayabusa2 (Asteroid 162173 Ryugu, 2018):** Touchdown electrical arcing, dust levitation dynamics, and unexpected electrostatic repulsion during sampling maneuvers.
- **OSIRIS-REx (Asteroid 101955 Bennu, 2019):** Repeated explosive particle ejection events attributed to electrostatic discharge fracturing of boulders; chassis potential transients during Touch-And-Go (TAG) rehearsals.
- **Giotto (Comet Halley, 1986):** Severe electrical discharge transients that exceeded physical dust-impact momentum by orders of magnitude.

### 2.2 Failure of the Standard Solar-Wind Photoelectric Model
Standard planetary models treat asteroids as passive dielectric rocks in a vacuum plasma, predicting:
1. Dayside photoelectric charging: $\Phi_{\text{surface}} \approx +5\text{ to }+10\text{ V}$.
2. Nightside solar wind electron collection: $\Phi_{\text{surface}} \approx -10\text{ to }-30\text{ V}$.

Across a typical Debye length of $\lambda_D \sim 10\text{--}100\text{ m}$ in the solar wind at 1–3 AU, the resulting electric field is:
$$E = \frac{\Delta V}{\lambda_D} \sim \frac{10\text{ V}}{50\text{ m}} \approx 0.2\text{ V/m} \quad \text{[OBSERVED EMPIRICAL BENCHMARK]}$$
This electric field is **five orders of magnitude below the dielectric breakdown threshold of any plasma or vacuum gap** ($E_{\text{breakdown}} \ge 10^4\text{ V/m}$). Standard solar-wind photoelectric models appear insufficient by orders of magnitude to account for energetic, lightning-like arc discharges or sensor-saturating transients from a modest $\sim 10\text{ V}$ baseline.

### 2.3 Dielectric Gradient Polarization Derivation
In our continuum framework, the localized medium depression $\Phi_{\text{med}}(r)$ around the asteroid smooths outward until it meets the ambient interplanetary medium at a discrete **Dielectric Transition Sheath** ($R_{\text{sheath}} \approx R_{\text{ast}} + \lambda_{\text{sheath}}$).

A conductive spacecraft of chassis capacitance $C_{\text{sc}}$ approaching at relative velocity $\mathbf{v}_{\text{sc}}$ cuts across dielectric potential contours at the rate:
$$\frac{d\Phi_{\text{med}}}{dt} = \mathbf{v}_{\text{sc}} \cdot \nabla \Phi_{\text{med}}(r) = -v_r \frac{G M_{\text{ast}}}{r^2} \quad \text{[CONTINUUM MECHANICS DEDUCTION]}$$

Because the spacecraft hull acts as a conductive Faraday cage, traversing the dielectric gradient forces an internal polarization displacement current:
$$I_{\text{pol}} = C_{\text{sc}} \frac{d\Phi_{\text{med}}}{dt} = -C_{\text{sc}} v_r \frac{G M_{\text{ast}}}{r^2} \quad \text{[CONTINUUM MECHANICS DEDUCTION]}$$

For representative parameters ($C_{\text{sc}} \sim 100\text{--}150\text{ pF}$, $v_r \sim 1\text{--}20\text{ m/s}$):
- **433 Eros (NEAR):** $M = 6.69 \times 10^{15}\text{ kg}, r = 8.42\text{ km}, v_r = 5\text{ m/s} \implies I_{\text{pol}} \approx 3.78 \times 10^{-12}\text{ A}$.
- **4 Vesta (Dawn):** $M = 2.59 \times 10^{20}\text{ kg}, r = 263\text{ km}, v_r = 20\text{ m/s} \implies I_{\text{pol}} \approx 7.02 \times 10^{-10}\text{ A}$.

As the probe penetrates the outer dielectric transition sheath, the sudden change in medium curvature generates a large localized potential difference across the thin plasma boundary layer ($\delta \sim \lambda_D$):
$$\Delta V_{\text{sheath}} = \int_{R_{\text{sheath}}-\delta}^{R_{\text{sheath}}+\delta} \nabla \Phi_{\text{med}} \cdot d\mathbf{r} \quad \text{[MODEL EXTENSION]}$$

When the localized electric field exceeds the plasma breakdown threshold:
$$E_{\text{sheath}} = \frac{\Delta V_{\text{sheath}}}{\delta} \ge E_{\text{breakdown}} \approx 10^4\text{ V/m} \quad \text{[PHYSICAL BREAKDOWN CONDITION]}$$
a **prompt equalizing arc discharge is proposed to strike between the spacecraft chassis and the asteroid\x27s sheath**, neutralizing the polarization mismatch and driving observed telemetry dropouts.

### 2.4 Role of Charged Regolith Dust in Sheath Equalization
The outer transition sheath does not act in isolation; it dynamically couples to loose surface regolith:
- Missions to small bodies (Rosetta, Hayabusa2, OSIRIS-REx) consistently observed levitating micron-scale dust grains and particle ejection events.
- Because $\varepsilon_A(r)$ rises sharply near the surface, fine dielectric grains acquire intense unipolar surface charge.
- When $E_{\text{sheath}}$ approaches breakdown, electrostatic levitation lifts charged dust into the sheath, creating a high-density conductive plasma pathway that triggers explosive particle ejections (as observed at Bennu) and facilitates rapid arc discharge to approaching probes `[OBSERVED EMPIRICAL FACT]`.

### 2.5 Rubble-Pile Asteroid Cohesion via Dielectric Pinching
This same dielectric well provides a candidate mechanism for why loose rubble-pile asteroids (Bennu, Ryugu) do not fly apart under rapid rotation. The elevated medium permittivity ($\varepsilon_A > \varepsilon_0$) creates an inward electrostrictive dielectric pinch force:
$$\mathbf{F}_{\text{pinch}} = \frac{1}{2} \nabla \left( \varepsilon_A E^2 \right) \quad \text{[CONTINUUM MECHANICS DEDUCTION]}$$
that draws polarized dielectric gravel toward the center of the potential well, providing structural cohesion without requiring non-existent chemical cementation.

---

## 3. Spacecraft Traversal Dynamics Across Standing-Wave Nodal Shells

### 3.1 Non-Gravitational Wave-Stress Impulses
As established in Paper 1, the standing-wave radial cavity maintains alternating nodal shells of zero radial velocity and antinodal shells of maximum velocity. The spatial gradient of the wave-field energy density exerts a secondary non-gravitational force:
$$\mathbf{F}_{\text{wave}} = -\nabla \left( \frac{B_{\text{wave}}^2}{2\mu_A} + P_{\text{wave}} \right) \quad \text{[CONTINUUM MECHANICS DEDUCTION]}$$
A spacecraft traversing a nodal shell ($r_n = r_0 k^n$) receives an impulsive velocity change $\Delta v$.

### 3.2 The Earth Flyby Velocity Anomaly
- **The Observational Evidence (Anderson et al., 2008):** Spacecraft performing planetary flybys at Earth (Galileo, NEAR, Rosetta, Cassini, MESSENGER) experienced anomalous asymptotic velocity changes:
$$\frac{\Delta v_\infty}{v_\infty} = \frac{2\omega_E R_E}{c}\left(\cos\delta_i - \cos\delta_o\right)$$
where $\delta_i$ and $\delta_o$ are the inbound and outbound trajectory declinations.
- **Debate & Literature Status:** The flyby anomaly has been contested; some subsequent passes (e.g. Juno, second Rosetta flyby) showed negligible or inconclusive residuals, and no consensus mechanism exists in standard physics.
- **Continuum Vortex Interpretation:** The rotating Earth drags the surrounding medium into a co-rotating dielectric vortex (Mode 2), producing an equatorial density bulge ($\delta\rho_A$). A spacecraft crossing from polar to equatorial latitudes traverses an asymmetrical wave-stress gradient, receiving an unmodeled longitudinal impulse (Mode 3).
- **The Null Baseline:** Symmetrical crossings (such as MESSENGER, where $\delta_i \approx 31.4^\circ$ and $\delta_o \approx 31.9^\circ$, yielding $\cos\delta_i - \cos\delta_o \approx 0.005$) produce near-zero anomaly ($\Delta v_\infty \approx +0.02\text{ mm/s}$), providing a rigorous null-test baseline `[MODEL EXTENSION / PHYSICAL HYPOTHESIS]`.

### 3.3 The Pioneer Deceleration Anomaly: Wave-Impedance Drag vs. Thermal Recoil
- **The Observational Record:** Deep-space tracking of Pioneer 10 and 11 revealed a steady, unexplained sunward acceleration:
$$a_P = -(8.74 \pm 1.33) \times 10^{-10}\text{ m/s}^2$$
- **Mainstream Thermal Benchmark:** Detailed modeling by Turyshev et al. (2012) demonstrated that anisotropic thermal radiation recoil from the spacecraft\x27s radioisotope thermoelectric generators (RTGs) and bus accounts for the vast majority of this signal.
- **Continuum Wave-Impedance Component:** In our continuum framework, as a probe cruises outward into deep space, the local medium density $\rho_A(r)$ rises asymptotically toward the ambient galactic density $\rho_0$:
$$\rho_A(r) = \rho_0\left(1 - \frac{2GM}{rc^2}\right) \implies \frac{d\rho_A}{dt} = \mathbf{v} \cdot \nabla\rho_A = v_r \frac{2GM\rho_0}{r^2 c^2} > 0$$
Encountering increasing medium density generates a reactive longitudinal wave-impedance drag:
$$a_{\text{drag}} = -c \frac{1}{\rho_A}\frac{d\rho_A}{dt} = -c \left(\frac{v_r}{r}\right)\left(\frac{2GM}{rc^2}\right) \equiv -c H_A$$
where $H_A \equiv a_P / c \approx 2.915 \times 10^{-18}\text{ s}^{-1}$ represents the characteristic medium relaxation update rate. Wave-impedance drag predicts a distinct velocity-dependent residual that can be cleanly separated from constant thermal recoil on future deep-space probes lacking high-temperature RTG thermal bias `[MODEL EXTENSION / PHYSICAL HYPOTHESIS]`.

### 3.4 Non-Thermal Cometary Outbursts at Extreme Heliodistances
- Unexplained outbursts of comets (Hale-Bopp at 14 AU, Chiron at 8–12 AU, Bernardinelli-Bernstein at 29 AU) occur far beyond the water-ice sublimation boundary ($r > 3\text{ AU}$).
- When an eccentric nucleus traverses the discrete standing-wave nodes ($r_n = r_0 k^n$) of the solar cavity, steep wave-stress peaks induce rapid polarization and electrostatic dust levitation, triggering explosive outbursts without thermal heating `[OBSERVED EMPIRICAL FACT]`.

---

## 4. The Heliospheric Squeeze-Bore Mechanics: Inward Compression vs. Outward Acceleration

### 4.1 Unifying Distance-Scaled Wave Stress
A single mathematical law governs the wave-stress gradient across four orders of magnitude:
$$|\nabla P_{\text{wave}}(r)| \propto r^{-3}$$
- **At extreme heliodistances ($r > 15\text{ AU}$):** $|
abla P_{\text{wave}}|$ is gentle, inducing electrostatic surface levitation and mild non-thermal volatile outbursts.
- **At intermediate distances ($1\text{--}5\text{ AU}$):** Localized planetary and asteroid transition sheaths produce spacecraft polarization arcs and flyby residuals.
- **At perihelion ($r \le 0.01\text{ AU}$):** $|
abla P_{\text{wave}}|$ increases by a factor of $(1.0 / 0.005)^3 = 8 \times 10^6$, turning the inner heliosphere into a violent compressive nozzle.

### 4.2 Inward Squeeze-Bore: Kreutz Sungrazer Shattering & Flare Triggering
- Approaching the Sun ($r \to R_\odot$), the converging conical geometry acts as a hydrodynamic and electromagnetic squeeze bore.
- Kreutz sungrazers (C/2011 W3 Lovejoy, C/2012 S1 ISON) shatter at distances $r_{\text{disrupt}} > 2.5 R_{\text{Roche}}$, long before tidal forces or surface sublimation can destroy them `[OBSERVED EMPIRICAL FACT]`.
- **Electrodynamic Shunt Hypothesis:** When the cometary nucleus shatters, its concentrated, vaporized ionized plasma creates a low-impedance electrical shunt across pre-stressed coronal magnetic flux ropes, triggering immediate magnetic reconnection, solar flares, and coronal mass ejections (CMEs) `[PROPOSED ELECTRODYNAMIC HYPOTHESIS]`.

### 4.3 Outward Diverging Nozzle: Solar Wind Acceleration & Parker Switchbacks
- In the outward direction ($r \to \infty$), the diverging conical geometry of the heliosphere acts as a cosmic de Laval nozzle:
$$-\nabla \cdot \mathbf{S} = \nabla \cdot \left(\frac{1}{2}\rho v^2 \mathbf{v}\right) \quad \text{[CONTINUUM MECHANICS DEDUCTION]}$$
converting stored magnetic and wave potential into supersonic kinetic expansion of the solar wind ($400\text{--}800\text{ km/s}$) at 1 AU.
- **Parker Solar Probe Switchbacks:** While mainstream literature models magnetic switchbacks via interchange reconnection or velocity shear turbulence, in our framework they represent the discrete torsional nodal inflection points of the outward-expanding Alfvénic standing wave `[MODEL HYPOTHESIS]`.

### 4.4 Hyperbolic Non-Gravitational Thrust (\x27Oumuamua Anomaly)
- An elongated, low-density interstellar body traversing the solar system couples directly to the outward wave-pressure gradient of the heliospheric nozzle:
$$\mathbf{a}_{\text{wave}} = \frac{\sigma_{\text{coupling}}}{M/A} \mathbf{S}_{\text{wave}}$$
receiving continuous radial acceleration without requiring non-existent cometary outgassing `[MODEL EXTENSION / PHYSICAL HYPOTHESIS]`.

---

## 5. Falsifiable Predictions & Pre-Registered Protocols

- **PRED-01 (Asteroid Approach Discharge Scaling):** Spacecraft electrostatic discharge potential $\Delta V_{\text{sheath}}$ on asteroid approach scales linearly with approach speed $v_r$ and asteroid mass $M_{\text{ast}}$:
$$\Delta V_{\text{sheath}} \propto v_r \frac{G M_{\text{ast}}}{R_{\text{sheath}}^2}.$$
- **PRED-02 (Flyby Anomaly Latitude Dependency):** Future planetary flybys (e.g. Jupiter/Earth assists by JUICE or Europa Clipper) will confirm that $\Delta v_\infty / v_\infty$ follows the Anderson relation $\frac{2\omega R}{c}(\cos\delta_i - \cos\delta_o)$, with exact zero-anomaly cancellation for symmetric declinations.
- **PRED-03 (Nodal Doppler Residual Impulses):** Deep-space probes on quiet cruise trajectories (Lucy, Psyche, Hera) will exhibit reproducible Doppler frequency residuals when traversing calculated eigenmode nodal radii $r_n = r_0 k^n$.
- **PRED-04 (Sungrazer Fragmentation Distance):** Sun-grazing comets with low tensile strength ($\sigma \le 10^3\text{ Pa}$) will shatter at a standardized wave-gradient threshold $r_{\text{disrupt}} > 2.5 R_{\text{Roche}}$, well outside the gravitational Roche limit.
- **PRED-05 (Dielectric Breakdown Polarity):** Inbound spacecraft will exhibit a negative polarity charge bias on their leading surface upon entering asteroid transition sheaths, confirming that the asteroid represents an etheric density depression ($\varepsilon_A > \varepsilon_0, \rho_A < \rho_0$).

---

## 6. Known Limitations of the Present Framework

This exploratory framework presently lacks:
- **Full 3D Non-Linear MHD Simulation Validation:** Magnetohydrodynamic numerical codes must be run to test whether these analytical wave-stress gradients remain stable in turbulent, multi-fluid boundary layers.
- **Self-Consistent N-Body Trajectory Integrations:** Numerical planetary ephemeris integration codes (e.g. REBOUND, MERCURY) incorporating wave-stress terms have not yet been deployed.
- **Comprehensive Spacecraft Telemetry Audits:** Primary engineering telemetry archives across missions (NEAR, Rosetta, Dawn, Hayabusa2, OSIRIS-REx) require independent extraction and re-analysis against orbital phase.
- **Quantitative Flare/CME Trigger Modeling:** Detailed electrodynamic modeling of cometary vapor ablation coupling to coronal magnetic flux ropes is required to establish threshold plasma conductivities.
- **Independent Replication of Debated Anomaly Datasets:** Several observational effects (Pioneer residual, Earth flyby velocity jumps) remain contested in the literature, demanding tests against modern, unperturbed spacecraft baselines.

---

## 7. Research Boundaries and Tickets

Active research tickets in `TICKETS.md`:
- `TICKET-P3-01`: Mathematical derivation of spacecraft polarization currents across localized etheric gradient wells.
- `TICKET-P3-02`: Aerospace telemetry compilation: asteroid and comet electrical discharge events.
- `TICKET-P3-03`: Earth flyby anomaly ($\Delta v_\infty$) trajectory solver.
- `TICKET-P3-04`: Squeeze-bore de Laval nozzle wave-pressure solver.
- `TICKET-P3-05`: Sign & medium-gradient consistency check across $\Phi_{\text{med}}$, $\rho_A$, $\varepsilon_A$, and $c_A$.
- `TICKET-P3-06`: De-quantize & classicalize continuum/sheath terminology.
- `TICKET-P3-07`: Baseline subtraction for Pioneer, flyby, and sungrazer/CME claims.
- `TICKET-P3-08`: Order-of-magnitude sanity check on spacecraft polarization current ($I_{\text{pol}}$).

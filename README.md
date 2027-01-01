# Membrane-Transport-CHEMENG150

## Step of Transport Phenomena:
1. Select the coordinate system and control volume.
2. Write the conservation equation.
3. Introduce the constitutive transport law.
4. Apply physical assumptions.
5. Obtain the governing differential equation.
6. Integrate and apply boundary conditions.
7. Calculate flux and total transfer rate.
8. Couple the result to a dynamic mass or energy balance if necessary.

- **Contents:**
  - Differential Shell Balances in Transport Phenomena
  - Steady-State Momentum Transfer
  - Steady-State Heat Conduction
  - Steady-State Molecular Diffusion
  - Mass Transfer Through Variable Cross-Section Membranes
  - Coupled Convection–Diffusion Transport
  - Pressure-Driven Membrane Separation

## Membrane Transport & Differential Shell Balances

How do we predict the amount of liquid passing through a membrane while retaining cells or other biological materials? In practice, modeling membrane filtration—such as tangential flow filtration (TFF)—requires coupling fluid mechanics, mass transfer, and membrane-specific transport.

## 1. Overview of Transport Phenomena

Three coupled transport phenomena govern membrane separation:

- **Momentum transfer:** Pressure drop, velocity profiles, and shear stress along the retentate channel.
- **Mass transfer:** Diffusion, convection, and concentration polarization in the fluid boundary layer adjacent to the membrane.
- **Membrane transport:** Solvent and solute passage through the membrane itself.

> **Mental model:** Mass transfer covers what happens in the fluid right up to and away from the membrane (the boundary layer), whereas membrane transport covers what actually crosses through the membrane.

## 2. Chemical Potential and Driving Forces

Molecules move across a membrane in response to a difference in chemical potential, $\Delta\mu_i$. A standard differential expression accounting for thermal, mechanical, chemical, and electrical contributions is:

$$d\tilde{\mu}_i = -\bar{S}_i\,dT + \bar{V}_i\,dP + RT\,d\ln a_i + z_i F\,d\psi$$

| Term | Driving Force |
| :--- | :--- |
| $-\bar{S}_i\,dT$ | Temperature difference |
| $\bar{V}_i\,dP$ | Pressure difference |
| $RT\,d\ln a_i$ | Chemical activity difference |
| $z_i F\,d\psi$ | Electrical potential difference |

For conventional TFF at approximately constant temperature and without an applied electric field, pressure and activity differences dominate:

$$\Delta\mu_i \approx \bar{V}_i\Delta P + RT\ln\left(\frac{a_{i,2}}{a_{i,1}}\right)$$

### Process Classification by Driving Force / Cutoff

- **Microfiltration (MF):** Typically used for cell retention and removal of particles.
- **Ultrafiltration (UF):** Typically used for protein concentration and buffer exchange.
- **Reverse Osmosis (RO):** Retains many small dissolved solutes while allowing water passage.
- **Dialysis:** Relies primarily on a concentration gradient rather than pressure-driven filtration.

## 3. Steady-State 1D Diffusion via Differential Shell Balance
<img width="837" height="496" alt="Screenshot 2026-12-26 at 5 29 11 PM" src="https://github.com/user-attachments/assets/bcf02cda-da06-4e66-ae2e-707fc481ba93" />
<img width="820" height="425" alt="Screenshot 2026-12-26 at 5 28 48 PM" src="https://github.com/user-attachments/assets/5a4fc36d-c19c-488c-934d-e003efab7984" />


The **Differential Shell Balance Method** establishes a local conservation equation over an infinitesimal control volume of thickness $\Delta z$ inside the membrane ($z \in [0, l]$), then integrates across the domain.

General problem-solving workflow:

$$\text{Conservation law} \to \text{Differential control volume} \to \text{Constitutive law} \to \text{Governing DE} \to \text{Boundary conditions} \to \text{Integration / Numerical solution}$$

### Workflow for a Plane (Slab) Membrane

1. **Finite shell balance** (no reaction, steady state, constant cross-sectional area $A$):
   $$N_i(z)A - N_i(z+\Delta z)A = 0$$
2. **Differential limit** (divide by the **volume** $A\Delta z$, take $\Delta z \to 0$, first principle of differential in calculus):
   $$\lim_{\Delta z \to 0}\frac{N_i(z+\Delta z)-N_i(z)}{\Delta z} = 0 \implies \frac{dN_i}{dz} = 0$$
3. **Constitutive equation** (Fick's first law with constant diffusivity $D_{i,B}$):
   $$N_i = -D_{i,B}\frac{dC_i}{dz} \implies \frac{d^2C_i}{dz^2} = 0$$
4. **Integration** over $z \in [0, l]$ with boundary concentrations $C_{i,L}$ and $C_{i,R}$:
   $$\int_0^l N_i\,dz = -D_{i,B}\int_{C_{i,L}}^{C_{i,R}} dC_i$$
   $$N_i = \frac{D_{i,B}}{l}(C_{i,L} - C_{i,R})$$
   $$C_i(z) = C_{i,L} + \frac{C_{i,R} - C_{i,L}}{l}z$$

Mathematically, this is a second-order ordinary differential equation boundary value problem (BVP).

### Flux vs. Flow Rate and Cross-Sectional Area ($A_1$)

| Quantity | Symbol | Typical Unit |
| :--- | :--- | :--- |
| Molar flux | $N_{i,z}$ | $\text{mol}/(\text{m}^2\cdot\text{s})$ |
| Cross-sectional area | $A_1$ | $\text{m}^2$ |
| Molar flow rate | $\dot{n}_i = N_{i,z}A_1$ | $\text{mol}/\text{s}$ |
| Control volume | $A_1\Delta z$ | $\text{m}^3$ |

Balances must be written on flow rates ($\dot{n}_i$), not directly on fluxes:

$$\frac{d(AN_{i,z})}{dz} = 0$$

For a slab with constant area $A_1$, $A_1$ cancels out of the profile ODE, but is required for total transport:

$$\dot{n}_i = A_1 D_{i,B}\frac{C_{i,L} - C_{i,R}}{l}$$

### Variable Cross-Section (Trapezoidal) Membrane

When cross-sectional area varies with position, $A = A(z)$, flux is position-dependent:

$$\frac{d}{dz}\left(-D_{i,B}A(z)\frac{dC_i}{dz}\right) = 0 \implies A\frac{d^2C_i}{dz^2} + \frac{dA}{dz}\frac{dC_i}{dz} = 0$$

Because $dA/dz \neq 0$, the steady-state concentration profile is no longer linear.

<img width="809" height="692" alt="Screenshot 2026-12-26 at 5 55 53 PM" src="https://github.com/user-attachments/assets/d98f08fc-b646-47d3-8d83-3d97b56a40e7" />


## 4. Analogy Across Transport Phenomena & Numerical Methods

### Steady-State Analogy (Heat vs. Mass)

| Property | Heat Transfer | Mass Transfer |
| :--- | :--- | :--- |
| Driving force | Temperature gradient | Concentration gradient |
| Flux | $q_z = -k\frac{dT}{dz}$ | $N_i = -D\frac{dC_i}{dz}$ |
| Governing ODE | $\frac{d^2T}{dz^2} = 0$ | $\frac{d^2C_i}{dz^2} = 0$ |
| Boundary conditions | $T(0),\,T(l)$ | $C_i(0),\,C_i(l)$ |
| Transfer resistance | $\frac{l}{kA}$ | $\frac{l}{DA}$ |

### Connection to Numerical Simulation

- **Differential shell balance:** Derives the governing differential equation.
- **Analytical solution:** Integrates the differential equation exactly.
- **Finite Difference Method (FDM):** Approximates derivatives on discrete points.
- **Finite Volume Method (FVM):** Applies conservation balances to discrete control volumes (closely aligned with shell balances and CFD tools such as ANSYS Fluent).
- **Finite Element Method (FEM):** Solves weak forms using elements and basis functions.

## 5. Unsteady-State (Transient) Transport

Constitutive laws (such as Fick's first law and Darcy's law) are **not** restricted to steady state. Transient behavior enters through the accumulation term in the conservation balance:

$$\text{In} - \text{Out} + \text{Generation} = \text{Accumulation}$$

For a constant-area membrane with volumetric reaction rate $R_i$:

$$N_i(z)A - N_i(z+\Delta z)A + R_i A\Delta z = A\Delta z\frac{\partial C_i}{\partial t} \implies \frac{\partial C_i}{\partial t} = -\frac{\partial N_i}{\partial z} + R_i$$

| Feature | Steady State | Unsteady State |
| :--- | :--- | :--- |
| Accumulation | $\frac{\partial C_i}{\partial t} = 0$ | $\frac{\partial C_i}{\partial t} \neq 0$ (in general) |
| Conservation form | $\frac{dN_i}{dz} = 0$ | $\frac{\partial C_i}{\partial t} = -\frac{\partial N_i}{\partial z}$ (no reaction) |
| Unknown dependency | $C_i = C_i(z)$ | $C_i = C_i(z,t)$ |
| Equation type | ODE | PDE |
| Required conditions | Boundary conditions | Initial and boundary conditions |

### Fick's Laws & Characteristic Diffusion Time

- **Fick's first law (constitutive):** $J_i = -D_i\frac{\partial C_i}{\partial z}$
- **Fick's second law (governing, pure diffusion, constant $D_i$):** $\frac{\partial C_i}{\partial t} = D_i\frac{\partial^2 C_i}{\partial z^2}$
- **Mass-transfer Fourier number:** $Fo_m = \frac{Dt}{l^2}$
- **Characteristic diffusion time:** $t_D = \frac{l^2}{D}$ (increasing thickness $l$ by $10\times$ increases $t_D$ by $100\times$).

### Transient Porous Flow (Darcy's Law)

With negligible pore-scale inertia, Darcy's law relates superficial velocity to pressure gradient:

$$v_z(z,t) = -\frac{k}{\mu}\frac{\partial P(z,t)}{\partial z}$$

Combined with fluid mass conservation for a saturated porous medium of porosity $\varepsilon$ and density $\rho$:

$$\frac{\partial(\varepsilon\rho)}{\partial t} + \frac{\partial(\rho v_z)}{\partial z} = 0$$

For a slightly compressible fluid/matrix under constant-property assumptions with storage coefficient $S_p$, this yields a pressure-diffusion PDE:

$$\frac{\partial P}{\partial t} = \frac{k}{\mu S_p}\frac{\partial^2 P}{\partial z^2}$$

### General Transient Advection–Diffusion–Reaction (ADR) Equation

For a homogeneous effective membrane model of constant area:

$$\frac{\partial C_i}{\partial t} = -\frac{\partial}{\partial z}\left(-D_i\frac{\partial C_i}{\partial z} + v_z C_i\right) + R_i$$

With constant $D_i$ and uniform $v_z$:

$$\frac{\partial C_i}{\partial t} + v_z\frac{\partial C_i}{\partial z} = D_i\frac{\partial^2 C_i}{\partial z^2} + R_i$$

*(For explicitly porous media using pore-fluid concentrations, include porosity in accumulation and define fluxes consistently.)*

### Unifying Transient Structure

| Transport | Constitutive Law | Simplified Transient PDE | Diffusivity Units |
| :--- | :--- | :--- | :--- |
| Momentum | Newton's law of viscosity | $\frac{\partial u}{\partial t} = \nu\frac{\partial^2 u}{\partial z^2}$ | $\nu$ ($\text{m}^2/\text{s}$) |
| Heat | Fourier's law | $\frac{\partial T}{\partial t} = \alpha\frac{\partial^2 T}{\partial z^2}$ | $\alpha$ ($\text{m}^2/\text{s}$) |
| Mass | Fick's law | $\frac{\partial C}{\partial t} = D\frac{\partial^2 C}{\partial z^2}$ | $D$ ($\text{m}^2/\text{s}$) |
| Porous flow | Darcy's law | $\frac{\partial P}{\partial t} = D_h\frac{\partial^2 P}{\partial z^2}$ | $D_h$ ($\text{m}^2/\text{s}$) |

## 6. Combined Mechanisms & Péclet Number Caveat

In a binary system, the molar flux combines diffusive and convective contributions:

$$N_{i,z} = -D_{i,B}\frac{dC_i}{dz} + x_i(N_{i,z} + N_{B,z})$$

where $x_i(N_{i,z} + N_{B,z})$ is the convective molar flux (or $C_i v_z$ in the superficial-velocity form $N_i = -D_{i,B}\frac{dC_i}{dz} + C_i v_z$). Neglecting the convective term yields pure diffusion, $N_{i,z} = -D_{i,B}\frac{dC_i}{dz}$.

**Limitation:** Dilute concentration alone does not guarantee negligible convection if solvent velocity is high. Evaluate the mass-transfer Péclet number:

$$Pe_m = \frac{|v_z|l}{D_{i,B}}$$

- $Pe_m \ll 1$: diffusion-dominated.
- $Pe_m \approx 1$: both mechanisms are significant.
- $Pe_m \gg 1$: convection-dominated.



## 7. Convection Notation, Pressure Coupling & Concentration Polarization

<img width="773" height="499" alt="Screenshot 2026-12-26 at 5 48 32 PM" src="https://github.com/user-attachments/assets/1d3cf4a3-a285-4e57-b65c-144c71effc52" />


The TFF concentration-polarization equation and the general mass-transfer convection equation describe the same physical mechanism using different notation. The key is to separate **what drives the fluid motion** from **how much solute the moving fluid carries**.

### 7.1 Comparing the Two Equations

- **TFF concentration polarization:** $J_{\mathrm{conv}} = J C(x)$, where $J$ is the permeate velocity and $C(x)$ is the local concentration.
- **General mass transfer:** $N_{i,\mathrm{conv}} = C_i v_z$, where $v_z$ is the bulk fluid velocity and $C_i$ is the species concentration.

Both originate from:

$$
\boxed{\text{Convective solute flux} = \text{Concentration} \times \text{Fluid velocity}}
$$

Dimensional check:

$$
\underbrace{\frac{\mathrm{mol}}{\mathrm{m^3}}}_{C_i}
\times
\underbrace{\frac{\mathrm{m}}{\mathrm{s}}}_{v_z}
=\underbrace{\frac{\mathrm{mol}}{\mathrm{m^2\,s}}}_{N_{i,\mathrm{conv}}}
$$

### 7.2 Where Pressure Difference Enters

Pressure difference determines the fluid velocity through Darcy's law:

$$
\boxed{J_v = \frac{k}{\mu L}\Delta P}
$$

The moving fluid then carries the solute:

$$
N_{i,\mathrm{conv}} = C_i J_v
$$

Substituting Darcy's law gives:

$$
\boxed{N_{i,\mathrm{conv}} = C_i\frac{k}{\mu L}\Delta P}
$$

Concentration and pressure difference are therefore not competing explanations for convection; they describe different stages of the same coupled process:

| Stage | Role | Expression |
| ----- | ----- | ----- |
| Driving force | Pressure difference | $\Delta P$ |
| Momentum transport | Darcy's law | $J_v = \dfrac{k\Delta P}{\mu L}$ |
| Fluid motion carries solute | Convective flux | $N_{i,\mathrm{conv}} = C_i J_v$ |
| Convective mass transfer | Coupled form | $N_{i,\mathrm{conv}} = \dfrac{C_i k\Delta P}{\mu L}$ |

### 7.3 Convection vs. Diffusion in TFF

- **Convection** (driven by bulk fluid movement toward the membrane): $N_{\mathrm{conv}} = C J_v$
- **Diffusion** (driven by the concentration gradient): $N_{\mathrm{diff}} = -D\frac{dC}{dx}$

Combined solute transport:

$$
\boxed{N_i = \underbrace{-D\frac{dC}{dx}}_{\text{Diffusion}} + \underbrace{C J_v}_{\text{Convection}}}
$$

Substituting Darcy's law for the fluid velocity in the ideal pressure-driven case:

$$
\boxed{N_i = -D\frac{dC}{dx} + C\frac{k\Delta P}{\mu L}}
$$

This directly links momentum transfer and mass transfer.

### 7.4 Why Concentration Polarization Occurs

If the membrane completely rejects the solute, steady state requires zero net solute transport through the membrane ($N_i = 0$):

$$
-D\frac{dC}{dx} + C J_v = 0 \implies C J_v = D\frac{dC}{dx}
$$

Integrating across a boundary layer of thickness $\delta$ from bulk concentration $C_b$ to wall concentration $C_w$ gives:

$$
\boxed{J_v = \frac{D}{\delta}\ln\frac{C_w}{C_b}}
$$

Pressure-driven convection pushes solute toward the membrane, while diffusion moves solute back toward the bulk fluid.

### 7.5 Numerical Example

Suppose:

- Fluid velocity: $J_v = 2 \times 10^{-6}\ \mathrm{m/s}$
- Solute concentration: $C = 100\ \mathrm{mol/m^3}$

Then:

$$
N_{\mathrm{conv}} = C J_v = 100(2 \times 10^{-6}) = 2 \times 10^{-4}\ \mathrm{mol/(m^2\cdot s)}
$$

- Doubling $\Delta P$ (at constant hydraulic resistance) doubles the convective flux.
- Doubling $C$ (at constant velocity) also doubles the convective flux.

### 7.6 Fundamental Transport Phenomena Comparison

| Transport Mechanism | Governing Law | Driving Force |
| ----- | ----- | ----- |
| Viscous momentum transport | $\tau = \mu\,\dfrac{du}{dy}$ | Velocity gradient |
| Pressure-driven porous flow | $J_v = -\dfrac{k}{\mu}\dfrac{dP}{dx}$ | Pressure gradient |
| Molecular mass diffusion | $N_{\mathrm{diff}} = -D\dfrac{dC}{dx}$ | Concentration gradient |
| Convective mass transport | $N_{\mathrm{conv}} = C v$ | Bulk fluid motion |
| Heat conduction | $q = -k_T\dfrac{dT}{dx}$ | Temperature gradient |
| Convective energy transport | $q_{\mathrm{conv}} = \rho c_p v(T - T_{\mathrm{ref}})$ | Bulk fluid motion |

Key takeaways:

- **Darcy's law** explains why and how fast the fluid moves.
- **Fick's law** explains how solute diffuses relative to the fluid.
- **Convective mass flux** explains how much solute is carried by the moving fluid.
- None of $Cv$, Darcy's law, or Fick's law are inherently restricted to steady state; the steady-state assumption enters when solving the conservation equation and deriving the integrated limiting-flux expression.

## 8. Equivalence of Velocity-Based and Molar-Flux-Based Flux Equations

The two forms of the binary convective–diffusive flux equation are mathematically equivalent provided $v_z$ is defined as the **molar-average velocity** of the mixture ($v^*$):

- **Equation 1 — velocity-based expression:**

$$
\boxed{N_{i,z} = -D_{i,B}\frac{dC_i}{dz} + C_i v_z}
$$

- **Equation 2 — molar-flux-based expression:**

$$
\boxed{N_{i,z} = -D_{i,B}\frac{dC_i}{dz} + x_i(N_{i,z} + N_{B,z})}
$$

### 8.1 Physical Quantities

| Symbol | Physical Meaning | Units |
| ----- | ----- | ----- |
| $C_i$ | Solute molar concentration | $\text{mol/m}^3$ |
| $C_B$ | Solvent molar concentration | $\text{mol/m}^3$ |
| $C_T = C_i + C_B$ | Total molar concentration | $\text{mol/m}^3$ |
| $x_i = C_i / C_T$ | Solute mole fraction | Dimensionless |
| $v_i$ | Average velocity of species $i$ | $\text{m/s}$ |
| $v_B$ | Average velocity of solvent $B$ | $\text{m/s}$ |
| $v^*$ | Molar-average mixture velocity | $\text{m/s}$ |
| $N_i$ | Total molar flux of species $i$ | $\text{mol/(m}^2\cdot\text{s)}$ |
| $J_i$ | Diffusive molar flux relative to $v^*$ | $\text{mol/(m}^2\cdot\text{s)}$ |

### 8.2 Molecular Diffusion vs. Convection

For solute $i$ in solvent $B$:

$$
\underbrace{N_i}_{\text{Total flux}} = \underbrace{J_i}_{\text{Diffusion}} + \underbrace{C_i v^*}_{\text{Convection}}
$$

- **Diffusion:** Molecular movement relative to the bulk mixture, producing net transport down a concentration gradient under Fickian assumptions.
- **Convection:** Bulk motion of the fluid mixture carrying the solute along with it.

Both contribute to the total solute flux measured from a stationary reference frame.

### 8.3 Mathematical Derivation of Equivalence

1. **Individual species fluxes:**

$$
N_i = C_i v_i, \qquad N_B = C_B v_B, \qquad N_T = N_i + N_B
$$

2. **Molar-average velocity:**

$$
\boxed{v^* = \frac{C_i v_i + C_B v_B}{C_i + C_B} = \frac{N_i + N_B}{C_T}}
$$

3. **Substitute into the convection term:**

$$
N_{i,\mathrm{conv}} = C_i v^* = C_i\left(\frac{N_i + N_B}{C_T}\right) \implies \boxed{C_i v^* = x_i(N_i + N_B)}
$$

4. **Substitute back into the total flux equation:**

$$
\boxed{N_i = -D_{i,B}\frac{dC_i}{dz} + x_i(N_i + N_B)}
$$

### 8.4 Origin of the Diffusion Term

By definition, diffusive molar flux is measured relative to $v^*$:

$$
J_i = C_i(v_i - v^*) = C_i v_i - C_i v^* = N_i - C_i v^* \implies \boxed{N_i = J_i + C_i v^*}
$$

For binary Fickian diffusion at constant total molar concentration:

$$
J_i = -C_T D_{i,B}\frac{dx_i}{dz} = -D_{i,B}\frac{dC_i}{dz} \implies \boxed{N_i = \underbrace{-D_{i,B}\frac{dC_i}{dz}}_{\text{Fickian diffusion}} + \underbrace{C_i v^*}_{\text{Bulk convection}}}
$$

### 8.5 Three Classical Physical Scenarios

- **Case A — Equimolar counterdiffusion ($N_i = -N_B$):** $N_i + N_B = 0 \implies v^* = 0$, reducing to pure diffusion:

$$
\boxed{N_i = -D_{i,B}\frac{dC_i}{dz}}
$$

- **Case B — Diffusion through stagnant solvent $B$ ($N_B = 0$):** Substituting into the general equation gives the Stefan-flow correction:

$$
N_i = -D_{i,B}\frac{dC_i}{dz} + x_i N_i \implies \boxed{N_i = -\frac{D_{i,B}}{1 - x_i}\frac{dC_i}{dz}}
$$

  For a dilute solute ($x_i \ll 1$), $(1 - x_i)^{-1} \approx 1$, so $N_i \approx -D_{i,B}\frac{dC_i}{dz}$.

- **Case C — Pressure-driven membrane transport ($N_i + N_B \neq 0$):** Approximating the mixture molar-average velocity by the Darcy velocity $v_z = -\frac{k}{\mu}\frac{dP}{dz}$ yields:

$$
\boxed{N_i = -D_{i,B}\frac{dC_i}{dz} - \frac{k C_i}{\mu}\frac{dP}{dz}}
$$

  | Contribution | Driving Force | Equation |
  | ----- | ----- | ----- |
  | Diffusion | Concentration gradient | Fick's law |
  | Convection | Pressure gradient (in this model) | Darcy's law |
  | Total solute transport | Both | Combined flux equation |

  *(For selective membranes, additional corrections for solute hindrance, partitioning, and osmotic pressure may be required.)*

### 8.6 Worked Flux Example: Diffusion vs. Convection

Consider a simplified membrane with:

- $D_{i,B} = 10^{-10}\ \text{m}^2/\text{s}$
- $l = 100\ \mu\text{m}$
- Local solute concentration $C_i = 5\ \text{mol/m}^3$
- Concentration gradient $dC_i/dz = -10^5\ \text{mol/m}^4$

At a bulk fluid velocity of $v^* = 1.0\ \mu\text{m/s}$ ($1.0 \times 10^{-6}\ \text{m/s}$):

- **Diffusion flux:** $-D_{i,B}\frac{dC_i}{dz} = 1.00 \times 10^{-5}\ \text{mol/(m}^2\cdot\text{s)}$ (66.7% of total)
- **Convection flux:** $C_i v^* = 5.00 \times 10^{-6}\ \text{mol/(m}^2\cdot\text{s)}$ (33.3% of total)
- **Total molar flux:** $N_i = 1.50 \times 10^{-5}\ \text{mol/(m}^2\cdot\text{s)}$
- **Mass-transfer Péclet number:** $Pe_m = \frac{|v^*|l}{D_{i,B}} = \frac{(1.0 \times 10^{-6})(1.0 \times 10^{-4})}{10^{-10}} = 1.0$

Even when the solute concentration is dilute, convection can be significant if solvent velocity is sufficiently large.

### 8.7 Scaling Criterion & Equation Hierarchy

Assuming $x_i(N_i + N_B) \approx 0$ solely from dilute concentration is not always sufficient in pressure-driven membrane systems. Use the mass-transfer Péclet number:

$$
\boxed{Pe_m = \frac{|v^*|l}{D_{i,B}}}
$$

| Condition | Dominant Mechanism |
| ----- | ----- |
| $Pe_m \ll 1$ | Diffusion |
| $Pe_m \sim 1$ | Diffusion and convection |
| $Pe_m \gg 1$ | Convection on the characteristic length scale |

Equation hierarchy for TFF modeling:

- **Conservation law:** $\frac{\partial C_i}{\partial t} = -\nabla\cdot N_i + R_i$
- **General species flux:** $N_i = J_i + C_i v^*$
- **Mass transfer (Fick's law):** $J_i = -D_i\nabla C_i$
- **Momentum transfer (Darcy's law):** $v = -\frac{k}{\mu}\nabla P$
- **Coupled transport model** (with consistent effective properties and velocity definitions):

$$
\frac{\partial C_i}{\partial t} = \nabla\cdot\left(D_i\nabla C_i + \frac{k C_i}{\mu}\nabla P\right) + R_i
$$



## 9. Tangential Flow Filtration (TFF) Limits & Coupled Modeling

<img width="834" height="562" alt="Screenshot 2026-12-26 at 5 31 07 PM" src="https://github.com/user-attachments/assets/96a0ce9f-daa3-4714-93d7-55e8fab39979" />


While introductory lectures (such as MIT TFF notes covering pressure-controlled to mass-transfer-controlled transitions) capture the baseline flux–TMP behavior, real hollow-fiber TFF systems are governed by competing hydraulic, thermodynamic, hydrodynamic, and fouling limits.

<img width="862" height="601" alt="Screenshot 2026-12-26 at 5 33 19 PM" src="https://github.com/user-attachments/assets/7d529348-5b8e-4e98-a0f1-2cbe7e5d6830" />
<img width="830" height="660" alt="Screenshot 2026-12-26 at 5 33 00 PM" src="https://github.com/user-attachments/assets/fa158a62-ba76-47fa-aef0-a610ccce9506" />

### Physical Limitations of TFF

| Limiting Mechanism | Governing Physics | Typical Lecture Coverage |
| ----- | ----- | ----- |
| Hydraulic resistance | Darcy's law | Basic resistance form |
| Osmotic pressure | Thermodynamics | Partial / simplified |
| Concentration polarization | Convection–diffusion | Film-theory limiting flux |
| Cake formation, compression, and pore blockage | Porous media & particle transport | Partial |
| Axial pressure drop and wall shear | Navier–Stokes equations | Not detailed |
| Time-dependent fouling | Dynamic mass balance | Not derived |

### Fundamental Governing Equations

1. **Continuity equation (conservation of mass):**

$$
\nabla\cdot\mathbf{u} = 0
$$

For incompressible flow through a hollow fiber of internal diameter $d$, axial flow rate $Q(z)$, and local permeate flux $J$:

   $$
   \frac{dQ}{dz} = -\pi d J
   $$

2. **Navier–Stokes (conservation of momentum):**

$$
\rho\left(\frac{\partial\mathbf{u}}{\partial t} + \mathbf{u}\cdot\nabla\mathbf{u}\right) = -\nabla P + \mu\nabla^2\mathbf{u}
$$

Under steady, locally fully developed laminar flow in a circular fiber:

$$
\frac{dP}{dz} = -\frac{128\mu Q(z)}{\pi d^4}, \qquad \tau_w = \frac{32\mu Q(z)}{\pi d^3}
$$


<img width="815" height="402" alt="Screenshot 2026-12-26 at 5 33 57 PM" src="https://github.com/user-attachments/assets/2fa0facb-c096-4dff-b113-edac2d4414f4" />




4. **Darcy's law (porous media transport):**

$$
J = \frac{TMP - \sigma\Delta\pi}{\mu(R_m + R_c + R_f)}
$$

where $R_m$ is membrane resistance, $R_c$ is cake resistance, $R_f$ is other fouling resistance, $\sigma$ is the reflection coefficient, $\Delta\pi$ is osmotic pressure difference, and $\mu$ is fluid viscosity.

5. **Convection–diffusion equation (concentration polarization):**

$$
\frac{\partial C}{\partial t} + \mathbf{u}\cdot\nabla C = \nabla\cdot(D_{\mathrm{eff}}\nabla C)
$$

Under steady-state 1D film theory with complete retention, $JC = D\frac{dC}{dx}$ integrates to:

$$
J_{\lim} = k_m\ln\left(\frac{C_g}{C_b}\right)
$$

### Particle Transport Physics (Beyond Molecular Diffusion)

For microbial fermentation and cell harvesting (e.g., bacteria or yeast), molecular diffusion alone often underpredicts back-transport:

* **Brownian diffusion** (Stokes–Einstein for spherical particles of radius $a$):

$$
D_B = \frac{k_B T}{6\pi\mu a}
$$

* **Shear-induced diffusion** (scaling with shear rate $\dot{\gamma}$ and volume fraction $\phi$):

$$
D_{\mathrm{shear}} \sim K a^2\dot{\gamma}\phi
$$

* **Effective diffusivity model:**

$$
D_{\mathrm{eff}} = D_B + D_{\mathrm{shear}}
$$

* **Hydrodynamic lift:** Lateral migration away from the wall, often represented as an additional migration velocity term in the convection–diffusion equation.

### Cake Formation and Dynamic Fouling

Let $m_c$ be cake mass per unit membrane area. A deposition–detachment balance is:

$$
\frac{dm_c}{dt} = \eta J C_b - k_{\mathrm{det}}(\tau_w)m_c
$$

With specific cake resistance $\alpha$ and a compressible-cake power law:

$$
R_c = \alpha m_c, \qquad \alpha = \alpha_0\left(\frac{\Delta P_c}{P_{\mathrm{ref}}}\right)^s
$$

Substituting into Darcy's law yields a time-dependent flux model:

$$
J(t) = \frac{TMP - \sigma\Delta\pi}{\mu\left[R_m + \alpha m_c(t) + R_f(t)\right]}
$$

### Critical Flux vs. Limiting Flux

| Property | Critical Flux ($J_{\mathrm{crit}}$) | Limiting Flux ($J_{\lim}$) |
| ----- | ----- | ----- |
| Meaning | Threshold for detectable or significant fouling | Approximate maximum steady flux under mass-transfer limits |
| Dominant physics | Particle deposition and adhesion | Concentration polarization and back-transport |
| Engineering role | Sustainable operating window (e.g., perfusion) | Upper-bound capacity estimate |
| Typical determination | Flux-stepping experiments | Flux–TMP curves or transport models |

*Illustrative reference point:* With $TMP = 0.80\text{ bar}$, clean permeance $= 60\text{ LMH/bar}$ (hydraulic flux $\approx 48.0\text{ LMH}$), $C_b = 20\text{ g/L}$, $C_g = 100\text{ g/L}$, and $k_m = 12\text{ LMH}$, the film-theory limit is $J_{\lim} = 12\ln(100/20) \approx 19.3\text{ LMH}$. If an assumed $J_{\mathrm{crit}} = 12.0\text{ LMH}$ is exceeded, fouling accumulation becomes a primary operational concern.

### Multi-Level Simulation Roadmap

| Level | Model Scope | Core Equations / Couplings |
| ----- | ----- | ----- |
| 1 | Membrane sizing | Overall mass balance, Darcy's law |
| 2 | Steady-state filtration limit | Convection–diffusion, concentration polarization |
| 3 | Spatial hollow-fiber simulation | Navier–Stokes, continuity, axial $TMP(z)$, local $J(z)$ |
| 4 | Dynamic fouling simulation | Particle transport, cake mass balance, $R_c(z,t)$, $R_f(z,t)$ |

In a fully coupled spatial–temporal formulation:

$$
J(z,t) = \frac{TMP(z,t) - \sigma\Delta\pi}{\mu\left[R_m + R_c(z,t) + R_f(z,t)\right]}, \qquad Q_p(t) = \int_A J(z,t)\,dA
$$

where local permeate flux feeds back into fiber continuity, concentration polarization, and dynamic cake evolution.

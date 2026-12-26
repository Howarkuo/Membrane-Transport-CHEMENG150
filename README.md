# Membrane-Transport-CHEMENG150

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

The **Differential Shell Balance Method** establishes a local conservation equation over an infinitesimal control volume of thickness $\Delta z$ inside the membrane ($z \in [0, l]$), then integrates across the domain.

General problem-solving workflow:

$$\text{Conservation law} \to \text{Differential control volume} \to \text{Constitutive law} \to \text{Governing DE} \to \text{Boundary conditions} \to \text{Integration / Numerical solution}$$

### Workflow for a Plane (Slab) Membrane

1. **Finite shell balance** (no reaction, steady state, constant cross-sectional area $A$):
   $$N_i(z)A - N_i(z+\Delta z)A = 0$$
2. **Differential limit** (divide by $A\Delta z$, take $\Delta z \to 0$):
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

## 7. Suggested Study Note Organization

- **Chapter:** Differential Shell Balances in Transport Phenomena
  - Steady-State Momentum Transfer
  - Steady-State Heat Conduction
  - Steady-State Molecular Diffusion
  - Mass Transfer Through Variable Cross-Section Membranes
  - Coupled Convection–Diffusion Transport
  - Pressure-Driven Membrane Separation

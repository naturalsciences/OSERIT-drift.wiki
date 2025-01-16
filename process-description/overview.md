# Overview

[[_TOC_]]

## List of processes

The processes are activated or not based on the config and request file.

- Drift
  - Horizontal advection
  - Vertical advection
  - Horizontal turbulent diffusion
  - Vertical turbulent diffusion
  - Beaching
  - "Sedimendation"
  - Resuspension
  - Out of domain

The vertical processes have a subtimstepping. They are executed multiple time per model timestep.

## Drift

The horizontal advection and diffusion are solved using either Runge-Kuta or Euler

### Horizontal advection

#### Advection velocity $⟨\vec{u}⟩$

$⟨\vec{u}⟩=D\vec{u}_w + \alpha_c\vec{u}_c+\vec{u}_{wave}$

- $\vec{u}_w$ : wind velocity at 10 meters, only for particles at the `surface`
- $\alpha_c$ : current drift factor
- $\vec{u}_c$ : current velocity, not for `airborne` particle
- $\vec{u}_{wave}$ : Stocke's drift (due to wave), not for airborne particle
- $D= \begin{Bmatrix} \alpha_{dw} & \alpha_{cw} \\ -\alpha_{cw} & \alpha_{dw}\end{Bmatrix}$
  - $\alpha_{dw}$ : downwind coefficient
  - $\alpha_{cw}$ : crosswind coefficient
  - The value of the crosswind coefficient can switch with a frequency rate of 4% per hour (Allen, 2005)

#### Velocity due to the wave (Daniel et al. 2003)

This part is very sensible to the water depth and can cause some extreme value in some case

$\vec{u}_w=\omega k H_s^2 \cfrac{\cosh(2kz)}{8\sinh^2(kh)}$

- $\omega$ : wave frequency : $k=\cfrac{2\pi}{T}$
- $T$ : wave period
- $k$ : wave number : $k=\cfrac{2\pi}{L}$
- $H_s$ : significant wave height (mean wave height from the highest third of waves)
- $z$ : particle distance (m) from the bottom
- $h$ : mean water depth
- $L$ : Wavelength : $L=CT$

In the code, the equation has been rewritten as:

$\vec{u}_w=\cfrac{\pi^2H^2_s\cosh(2kz)}{2CT^2\sinh^2(kh)}$

##### Wave celerity

Should be from Hunt’s method (1979).

$C=\sqrt{\cfrac{\beta}{\gamma+\cfrac{1}{1+\gamma(0.6667+\gamma(0.3556+\gamma(0.1608)+\gamma(0.06321+\gamma(0.02744+0.01\gamma))))}}}$

- $\gamma=\cfrac{\omega^2h}{g}$
- $g=9.81$
- $\beta=gh$  (if h is smaller than 1m, it is put to 1m)

### Vertical advection

The particle that are advected vertically are the particles `dispersed`, in the `water column`, `degraded` or `dissolved`.

### Vertical turbulent dispersion

Only for particle in the `water column`, `dispersed`, `dissolved` or `degraded`.

$w'=R_n\sqrt{\cfrac{2K_z}{\Delta t}}$

- $\Delta t$ is the vertical subtimestep duration
- $K_z$ can be computed from multiple manner:

#### From request

$K_z$ is defined in the request file

#### From model

$K_z$ is defined in the forcings files

#### Johanssen 1982

$K_z=0.028\cfrac{H_s^2}{T}e^{-2kz}$

- $H_s$ : significant wave height
- $T$ : wave period
- $z$ : depth of particle
- $k$ : wave number

### Horizontal turbulent diffusion (Wang et al. 2008)

Does not affect aprticle in the `atmosphere`, `seabed`, `out`, `stranded`.

$u'=R_n\sqrt{\cfrac{4K_x}{\Delta t}}\cos(\phi)$

$v'=R_n\sqrt{\cfrac{4K_y}{\Delta t}}\sin(\phi)$

- $R_n$ : Normally distributed with mean equal 0 and std 1
- $K_x$ and $K_y$ : diffusion coefficient defined in the request file, except for particle at the `surface` if the spreading is activated.
- $\phi$ : random angle uniformly distributed
- $\Delta t$ is the model timestep

#### Current

These particle have the vertical current added to their vertical velocities.

### Beaching

Particle at the `surface` that get on a dry cell become stranded. The other state are put back at their previous location when this happens.

### "Sedimentation"

Particle at less than 1 meter from the seabed and that are not `dispersed`, `dissolved` or in the `atmosphere`

### Out of domain

If the particle is outside of the last grid, it become `out of domain`

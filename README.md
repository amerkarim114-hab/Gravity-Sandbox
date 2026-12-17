<!-- ak-author -->
<p align="center">
  <a href="https://eng-amer-karim.vercel.app"><img src="author.png" width="88" height="88" alt="Eng. Amer Karim"></a><br>
  <a href="https://eng-amer-karim.vercel.app"><b>Eng. Amer Karim</b> — Senior 2027 · One Day or Day One</a>
</p>

---

# GRAVITY — an N-body sandbox in 3D

Every body pulls on every other body. Six systems to start from, live time-scale control,
trails, and a running total-energy readout that shows how well the integration is holding up.

**Live:** https://amerkarim114-hab.github.io/Gravity-Sandbox/

## Systems

| Preset | What it is |
| --- | --- |
| Figure-eight three-body | The Chenciner–Montgomery periodic solution: three equal masses chasing each other around one curve |
| Binary stars + planets | Two heavy stars with six light bodies orbiting the pair |
| Disk galaxy | A two-armed disk of 80–220 particles rotating around a central mass |
| Two galaxies colliding | Two such disks on a collision course |
| Star cluster | A spherical cloud with a spread of velocities |
| Sun and planets | One dominant mass with six circular orbits |

## The integration

- Acceleration `a = G·m·r̂/r²` with a softened denominator (`r² + ε²`) so close passes stay finite.
- Velocity Verlet: half-kick, drift, recompute, half-kick. Over one figure-eight period the total
  energy drift is below 0.001% and the orbit closes to within 0.02 units.
- Energy readout is kinetic plus potential summed over every pair, updated twice a second.

## Stack

JavaScript (ES modules, no build step), Three.js r160, plain CSS custom properties for the two
themes, bilingual English / Arabic interface with a full right-to-left switch.

## Run it

Open `index.html`. The only network request is the Three.js module from unpkg.

---

Built by Amer Karim.

NeuroMechanical Modeling - Sibernetic
=====================================

While our ultimate goal is to simulate every cell in the _C. elegans_, we are starting out by building a model of its body, its nervous system, and its environment. [Sibernetic](https://openworm.org/sibernetic/) is the home of the C++ code base that implements the core of the model. We have implemented an algorithm called Smoothed Particle Hydrodynamics (SPH) to simulate the body of the worm and its environment using GPUs. This algorithm has been initially worked out in C++ (with OpenGL visualization).

## What It Does

Simulates the _C. elegans_ body as ~100K particles using Smoothed Particle Hydrodynamics (SPH):

| Particle Type | Count | Role | DD Reference |
|---------------|-------|------|--------------|
| Liquid | ~50K | Surrounding fluid medium | DD001 |
| Elastic | ~30K | Body wall, muscles, cuticle | DD001 |
| Boundary | ~20K | Substrate surface | DD001, DD018 |

**Key algorithm:** PCISPH (Predictive-Corrective Incompressible SPH) pressure solver, implemented in C++ with GPU acceleration (OpenCL).

## Current Status (Phase 0)

**Accepted and working:**

- 3D body model with fluid-structure interaction
- Muscle activation produces emergent undulatory locomotion
- Validated against Schafer lab kinematics (DD010 Tier 3: speed, wavelength, frequency within +/-15%)

To get a quick idea of what this looks like, check out the [latest movie](https://www.youtube.com/watch?v=SaovWiZJUWY). In this movie you can see a simulated 3D _C. elegans_ being activated in an environment. Its muscles are located around the outside of its body, and as they turn red, they are exerting forces on the body that cause the bending to happen.

## Previous accomplishments

-   Physics tests
-   Initial worm crawling
-   Published: [Sarma et al. 2018](https://doi.org/10.1098/rstb.2017.0382)

## Issues list

All issues related to the [Sibernetic code base](https://github.com/openworm/OpenWorm/issues?direction=desc&labels=sibernetic&page=1&sort=comments&state=open) can be found on GitHub.

## Associated Repositories

| Repository | Description | Language |
|------------|-------------|----------|
| [Smoothed-Particle-Hydrodynamics](https://github.com/openworm/Smoothed-Particle-Hydrodynamics) | The Sibernetic code base — C++ implementation of SPH customised for OpenWorm | C++ |
| [ConfigurationGenerator](https://github.com/openworm/ConfigurationGenerator) | Generation of start scene configuration for PCISPH solver | JavaScript |
| [CyberElegans](https://github.com/openworm/CyberElegans) | Circa 2010 neuromechanical prototype ([archived](../archived_projects.md#cyberelegans-2010-2014)) | C++ |

---

## Continue Reading

- **[c302](c302.md)** — The neural network framework that drives Sibernetic
- **[Docker simulation stack](docker.md)** — Running the complete simulation
- **[Validation Framework](../validation.md)** — How body physics outputs are validated
- **[Projects Overview](../projects.md)** — All active projects

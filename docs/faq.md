Frequently Asked Questions
==========================

OpenWorm general
----------------

### Why _C. elegans_?

The tiny worm _C. elegans_ is by far the most understood and studied animal with a brain in all of biology -- first genome mapped, exactly 302 neurons with a complete connectome, and three Nobel prizes awarded for work on it. When making a complex computer model, it is important to start where the data are the most complete. For the full story, see the [Background](background.md) page.

### What does the real worm do?

It has all sorts of behaviors! Some include:

-   It finds food and mates
-   It avoids toxins and predators
-   It lays eggs
-   It crawls and there are a bunch of different crawling motions

### Do you simulate all that?

Yes! Today we simulate crawling (302 neurons + 95 muscles + body physics, validated against Schafer lab kinematics). Our roadmap adds cell-type specialization, sensory responses, organ systems (pharynx, intestine, egg-laying), and ultimately all 959 somatic cells. The main point is that we want the worm's overall behavior to **emerge from the behavior of each of its cells put together**. Each behavior is formally specified in a Design Document with quantitative validation targets. See the Phase Overview for the complete phase-by-phase plan.

### So say the virtual organism lays eggs. Are the eggs intended to be new, viable OpenWorms, or is fertilization not a goal?

Right now we aren't addressing the egg laying or development capacity, however, the worm does have the [best known developmental history of any organism](https://docs.google.com/file/d/0B_t3mQaA-HaMbEtfZHhqUmRIX1E/edit?usp=sharing) so it would be really interesting to work on a computational development model.

### Does it need to know how to be a worm to act like a worm?

The "logic" part comes from the dynamics of the neurons interacting with each other. It is a little unintuitive but that's what makes up how it "thinks". So we are simulating those dynamics as well as we can rather than instructing it what to do when.

### Given all that we DON'T know about _C. elegans_ (all the various synaptic strengths, dynamics, gap junction rectification, long-range neuromodulation, etc.), how do you know the model you eventually make truly recapitulates reality?

All models are wrong, some models are useful :) We must have the model make a prediction and then test it. Based on how well the model fits the available data, we can quantify how well the model recapitulates reality.

We now have a formal **3-tier validation framework** (DD010):

- **Tier 1:** Single-cell electrophysiology (patch clamp comparison)
- **Tier 2:** Circuit-level functional connectivity (must correlate r > 0.5 with [Randi 2023](https://doi.org/10.1038/s41586-023-06683-4) whole-brain imaging)
- **Tier 3:** Behavioral kinematics (speed, wavelength, frequency within +/-15% of Schafer lab database)

**Tiers 2 and 3 are blocking** — code cannot merge if validation regresses. See the [Validation page](validation.md) for details.

### Is there only one solution to all those variables in the connectome that will make a virtual _C. elegans_ that resembles a real one, or are there multiple?

It is very likely to be multiple, [given what we know about the variability of neuronal networks in general](https://doi.org/10.1038/nn1312) (Prinz, Bucher & Marder 2004). One technique to deal with this is to [generate multiple models that work](https://doi.org/10.1038/nrn3056) (Marder & Taylor 2011) and analyze them under different conditions. What we are after is the [solution space that works](https://doi.org/10.1371/journal.pcbi.0020094) (Achard & De Schutter 2006, see Fig 6 for an example), rather than a single solution.

### Why not start with simulating something simpler? Are nematodes too complex for a first go at whole organism simulation?

Nematodes have been studied far more than simpler multi-cellular organisms, and therefore more data exist that we can use to build our model. We would need to get, for example, another connectome and another anatomical 3D map whereas in _C. elegans_ they already exist. The community of scientists using _C. elegans_ as their model organism is much larger than communities that studying simpler multi-cellular organisms, so the effect of the community size also weighed in on the decision.

### When do you think the simulation will be "complete", and which behaviors would that include?

Completion is a functional standard -- so it is complete when it fits all available data about worm behavior. Today, the gold standard for available data about worm behavior is encapsulated in the WormBehavior database, [described here](https://www.youtube.com/watch?v=YdBGbn_g_ls). More information from [the paper](https://www.dropbox.com/s/tqr3abcrr8dt3bi/A%20database%20of%20Caenorhabditis%20elegans%20behavioral%20phenotypes.%20-%20Yemini%20et%20al.%20-%202013.pdf).

At the moment we are focusing on integrating an electrophysiological simulation of the nervous system with a elastic matter and fluid dynamics simulation for how the body of the worm interacts with the environment. You can [read more about this here](https://github.com/openworm/OpenWorm/wiki/Project-overview)

Once the simulation of the nervous system is driving the physics-enabled body of the worm around a simulated petri dish, it will be comparable to the WormBehavior database. The degree of overlap between the simulated worm and the behavior of real worms will be very interesting to see --we are very curious to find this out!

### Currently, what are your biggest problems or needs?

To make this project move faster, we'd love more help from motivated folks. Both programmers and experimentalists. We have a lot we want to do and not enough hands to do it.

Read more about ways to help [on our website](https://www.openworm.org/get_involved.html) or check the [contributor guide](community.md).

### Where I could read about your "to do's?"

We have a set of [high level milestones](https://github.com/openworm/OpenWorm/issues/milestones) for the modeling direction we are taking up on GitHub. We also have [a master board of all issues](https://github.com/orgs/openworm/projects/9) across all our GitHub repositories that show a bunch of programming tasks we are working on.

### How do I know which issues are safe to work on? How do I know I won't be stepping on any toes of work already going on?

We primarily use [Slack](https://openworm.org/contacts.html) for coordination. If you are interested in helping with an issue but don't know if others are working on it, ask in the relevant Slack channel. You can also comment on the GitHub issue directly. All contributors are advised to announce their intent on Slack or GitHub as soon as they start working on a task.

In general, you won't step on any toes though -- multiple people doing the same thing can still be helpful as different individuals bring different perspectives to the table.

For a structured approach, see the [contributor progression model](contributing/contributor-progression.md) (Observer to Senior Contributor, L0-L5).

### Do you all ever meet up somewhere physically?

The core OpenWorm team has met in person several times, including early meetings in [Paris (July 2014)](https://openworm.tumblr.com/post/57193347335/community-updates-from-openworm-in-paris) and London (Fall 2014). We use Slack and video calls to meet face to face on a regular basis.

OpenWorm simulation and modeling
--------------------------------

### What is the level of granularity of these models (ie. cells, subcellular, etc.), and how does that play out in terms of computational requirements?

In order to make this work we have to make use of abstraction in the computer science sense, so something that is less complex today can be swapped in for something more complex tomorrow. This is inherent in the design of the simulation engine we are building

Right now our model of the electrical activity neurons is based on the Hodgkin Huxley equations. The muscles and the physical body of the worm are governed by an algorithm known as "smoothed particle hydrodynamics." So our initial complexity estimates are based on asking how much CPU horsepower do we need for these algorithms.

### What's the data source for your computer simulation of the living worm?

There is not a single data source for our simulation; in fact one of our unique challenges is coming up with new ways to work out how to integrate multiple data sets together. Key datasets include:

-   [The Virtual Worm (3D atlas of _C. elegans_ anatomy)](https://caltech.wormbase.org/virtualworm/)
-   [The _C. elegans_ connectome](https://www.wormatlas.org/neuronalwiring.html) — accessed via [ConnectomeToolbox (cect)](https://github.com/openworm/ConnectomeToolbox)
-   [CeNGEN single-cell transcriptomics](https://cengen.shinyapps.io/CengenApp/) — drives cell-type differentiation
-   [Randi 2023 whole-brain calcium imaging](https://pubmed.ncbi.nlm.nih.gov/36859544/) — Tier 2 validation target for functional connectivity
-   [Ripoll-Sanchez 2023 neuropeptide connectome](https://pubmed.ncbi.nlm.nih.gov/37080210/) — 31,479 interactions feeding the neuropeptide model
-   [Schafer lab WCON behavioral database](https://wormbehavior.mrc-lmb.cam.ac.uk/) — Tier 3 validation target for behavioral kinematics

### Has there been previous modeling work on various subsystems illustrating what level of simulation is necessary to produce observed behaviors?

There have been [other modeling efforts in _C. elegans_ and their subsystems](https://www.artificialbrains.com/openworm#similar), as well as in academic journal articles. However, the question of "what level of simulation is necessary" to produce observed behaviors is still an open question.

### How are neurons simulated today?

Our neural models are implemented in the [c302 framework](https://github.com/openworm/c302). c302 generates NeuroML2 networks at multiple levels of biophysical detail:

There are a wide variety of ways to simulate neurons, as shown in figure 2 of [Izhikevich 2004](http://www.ncbi.nlm.nih.gov/pubmed/15484883).

| Level | Cell Type | Synapses | Use Case |
|-------|-----------|----------|----------|
| A | Integrate-and-Fire | Event-driven | Topology testing |
| B | IAF + Activity | Event-driven | Community extensions |
| C | HH conductance-based | Event-driven | Working |
| **C1** | **HH + graded synapses** | **Graded** | **Recommended default** |
| D | Multicompartmental HH | Event-driven | Specialized studies |

**Level C1 is the default** because _C. elegans_ neurons communicate via graded potentials (not action potentials), and graded synapses are essential for coupling with the body physics ([Sibernetic](Projects/sibernetic.md)).

### What is the connection between the basic properties of _C. elegans_ neurons and human neurons?

_C. elegans_ neurons do not spike (i.e. have [action potentials](https://en.wikipedia.org/wiki/Action_potential)), which makes them different from human neurons. However, the same mathematics that describe the action potential (known as the [Hodgkin-Huxley model](https://en.wikipedia.org/wiki/Hodgkin%E2%80%93Huxley_model), used in DD002) also describe the dynamics of neurons that do not exhibit action potentials. The biophysics of the neurons from either species are still similar in that they both have [chemical synapses](https://en.wikipedia.org/wiki/Chemical_synapse), both have [excitable cell membranes](https://en.wikipedia.org/wiki/Cell_membrane), and both use [voltage sensitive ion channels](https://en.wikipedia.org/wiki/Voltage-gated_ion_channel) to modify the [electrical potential across their cell membranes](https://en.wikipedia.org/wiki/Membrane_potential).

### What is the level of detail of the wiring diagram for the non-neuron elements?

There is a map between motor neurons and muscle cells in the published wiring diagram. Beyond that, DD016 (Connectome Data Access) specifies the ConnectomeToolbox (cect) as the canonical API for all connectivity data. The Witvliet developmental series (8 stages) and Ripoll-Sanchez neuropeptide connectome provide additional non-synaptic interaction data.

### What is SPH?

[Smoothed Particle Hydrodynamics](https://en.wikipedia.org/wiki/Smoothed-particle_hydrodynamics#Uses_in_solid_mechanics) — a mesh-free method for simulating fluid and solid mechanics using particles. More information is [available online.](https://www.zora.uzh.ch/29724/1/Barbara.pdf)

### What are you doing with SPH?

We are building the body of the worm using particles that are being driven by SPH. This allows for physical interactions between the body of the worm and its environment.

OpenWorm code reuse
-------------------

### What are LEMS and jLEMS?

[LEMS (Low Entropy Model Specification)](https://lems.github.io/jLEMS/) is a compact model specification that allows definition of mathematical models in a transparent machine readable way. [NeuroML 2.0](https://docs.neuroml.org/Userdocs/NeuroMLv2.html) is built on top of LEMS and defines component types useful for describing neural systems (e.g. ion channels, synapses). [jLEMS](https://lems.github.io/LEMS/) is the Java library that reads, validates, and provides basic solving for LEMS. A utility, [jNeuroML](https://github.com/NeuroML/jNeuroML), has been created which bundles jLEMS, and allows any LEMS or NeuroML 2 model to be executed, can validate NeuroML 2 files, and convert LEMS/NeuroML 2 models to multiple simulator languages (e.g. NEURON, Brian) and to other formats.

### What about Geppetto, OSGi, Spring, Tomcat, Virgo, and Maven?

These were core technologies for the [Geppetto simulation platform](archived_projects.md#geppetto-web-platform-2014-2020), which served as our primary visualization and simulation environment from 2014-2020.

See [Archived Projects](archived_projects.md) for the full historical context.

OpenWorm links and resources
----------------------------

### Do you have a website?

<https://openworm.org>

### Where can I send my inquiries about the project?

<info@openworm.org>

### Where can I find the "worm browser"?

<https://browser.openworm.org>

### How do I join the community?

We primarily use [Slack](https://openworm.org/contacts.html) for day-to-day communication. Fill out our [volunteer application form](https://goo.gl/3ncZWn) to get an invite.

### Where are downloads located?

<https://www.openworm.org/downloads.html>

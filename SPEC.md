# Earth-scale quantum computer

## 1. Project premise

Explore whether a quantum computer could be grown or assembled at planetary scale: giant arrays of herbertsmithite mirrors coupled through unknown layered fabrication to photonic control systems and ionic devices.

The corrected initial working hypothesis is:

> **Herbertsmithite is part of the optical input factor: giant arrays receive light over many angles and reflect, split, redirect, or otherwise transform it into controlled optical channels that drive downstream ionic devices.**

The material may also provide quantum-spin behavior, but this specification's primary architectural role for herbertsmithite is the optical mirror/input array—not merely a passive quantum substrate.

The phrase **"the size of the Earth"** is an architectural scale target, not a claim that a single coherent quantum state can span the planet. The design must distinguish:

- one fault-tolerant quantum computer;
- a tightly coupled quantum-computing network;
- a planetary distributed system containing many independent quantum modules.

Those are materially different engineering problems.

## 2. Starting point from the source talk

The source talk introduces herbertsmithite as a possible quantum-matter platform. Its copper ions carry quantum spins, while zinc layers separate copper-ion planes. The talk discusses frustrated magnetic geometry, entanglement, spin liquids, defects, and the challenge of manipulating individual qubits rather than merely measuring a collective response.

The talk does **not** establish this project's proposed Earth-scale architecture, trillion-input optical control system, or ionic-device interface. Those are new project hypotheses and must be tested independently.

See [`docs/VIDEO_NOTES.md`](docs/VIDEO_NOTES.md) for the source link and transcript-derived notes.

## 3. Proposed system layers

### 3.1 Fabricated elemental layer and herbertsmithite optical mirror array

Before the herbertsmithite mirror is an explicitly fabricated layer. Its element or elemental composition is currently **unknown**. The layer is included to show fabrication provenance: the mirror is part of a manufactured stack, not an unexplained raw object.

The fabrication record for this layer must eventually include its element/composition, deposition or growth method, thickness, lattice relationship, surface treatment, defects, and interface with herbertsmithite. Until those are known, the model must label it `ELEMENT UNKNOWN` rather than inventing a material.

Primary role of the herbertsmithite layer in this architecture: an array of optical mirror elements forming part of the input and routing factor.

The target concept is a giant array of herbertsmithite mirrors that can accept incident light over many directions and reflect it into the next fabricated layer. The phrase **"from any direction"** is a design target for wide-angle or multi-angle acceptance; it is not yet a demonstrated material property.

Any additional optical, ionic, electronic, or photonic function is currently **unknown**. The working manufacturing analogy is layered fabrication: additional layers may be deposited, patterned, or attached on top of the herbertsmithite mirror in a way analogous to the stacked layers used in modern CPU production. We should not assign those layers a function until the concept is defined.

Candidate implementation questions include:

- natural crystals versus engineered herbertsmithite films, facets, or composites;
- crystal orientation and angular response;
- reflection, scattering, diffraction, or resonant coupling mechanism;
- wavelength, polarization, and phase selectivity;
- whether each element is independently tunable;
- how arrays avoid optical crosstalk and destructive interference;
- what unknown layers are fabricated on top of the mirror;
- how the layered structure couples to fibers, waveguides, and ionic chambers.

Required properties:

- reproducible crystal growth or fabrication;
- controllable spin Hamiltonian;
- individually addressable or locally addressable quantum degrees of freedom;
- long enough coherence and relaxation times for useful operations;
- a demonstrated measurement channel;
- defect and impurity densities low enough for the selected error-correction code;
- integration with optical, microwave, magnetic, or electrical control.

The current source material identifies substantial obstacles, including copper substitutions in nominally non-magnetic zinc sites. Material purity and defect control are therefore first-order architecture constraints, not manufacturing details to defer.

### 3.2 Hollow Core Fiber

A named virtual tunnel connects the herbertsmithite mirror array to the unknown layers: **Hollow Core Fiber**. In this concept it is a low-interaction optical path for reflected light. The actual hollow-core geometry, guidance mechanism, coupling surfaces, loss budget, angular acceptance, and fabrication method remain unspecified.

### 3.3 Unknown layered interface

The function of the material or device layers placed on top of the herbertsmithite mirror is intentionally **unknown** at this stage. Do not call this stage a prism, modulator, splitter, or conditioning block until the operator defines the intended mechanism.

The fabrication concept is layered, like modern CPU production: herbertsmithite is the mirror/base layer, and additional unknown layers are built over it. The eventual layers may interface with photonic control, fibers, and ionic devices, but their structure and function remain open.

### 3.4 Photonic control fabric

Working hypothesis: after reflection from the herbertsmithite mirror and passage through the unknown layered interface, an extremely large optical-control fabric distributes channels to quantum and ionic devices through hierarchical addressing rather than one independent laser per chamber.

The phrase **"trillions of laser inputs"** is intentionally provisional. The architecture must compare:

1. one laser per control channel;
2. wavelength-division multiplexing;
3. spatial-light-modulator or metasurface addressing;
4. integrated photonic waveguides and resonators;
5. optical switching trees;
6. shared local oscillators with cryogenic or room-temperature modulators.

A design with a trillion logical control channels is not automatically a design requiring a trillion physically independent lasers. The bill of materials, optical power, heat load, crosstalk, calibration burden, and failure containment must be modeled explicitly.

### 3.5 Rubin Observatory-inspired optical collector and experiments

The far-end collector is **inspired by the Vera C. Rubin Observatory**, not an actual Rubin receiver and not a claim that the observatory can perform this role. Its primary mirror is a visual scale reference.

Crystals at the focal interface capture or couple the collected light into fibers. Those fibers are then routed to different experiments. The experiment types, crystal attachment method, coupling efficiency, bandwidth, losses, and fiber routing remain open.

### 3.6 Ionic devices and multi-angle laser readout

The ionic devices are not assumed to be readable from one direction. The experiment requires many lasers aimed from many directions around the ionic array so the internal matter state can be interrogated through angularly diverse optical measurements.

The readout architecture must record, for every laser/readout channel:

- laser position and pointing direction;
- wavelength and bandwidth;
- power and pulse shape;
- phase, polarization, and timing;
- target chamber or volume;
- detector position and collection geometry;
- measured response and calibration;
- crosstalk, saturation, and missing channels.

The initial project proposal uses **ionic devices** as the local transduction and control layer between photonics, materials, and classical electronics. This term must be defined experimentally. Candidate meanings include:

- ion-trap or trapped-ion elements;
- solid-state ionic conductors or memristive devices;
- electrochemical control elements;
- ion-sensitive or ionically gated spin devices;
- ionic routing, sensing, or adaptive calibration elements.

No single one of these should be assumed. The first milestone is a taxonomy and a comparison against photonic, electronic, microwave, and magnetic control approaches, followed by a multi-angle laser readout test on a small ionic volume.

### 3.7 Classical coordination and fault management

A planetary-scale system requires a classical control plane for:

- calibration and drift tracking;
- syndrome extraction and decoding;
- timing distribution;
- optical and cryogenic resource allocation;
- device health monitoring;
- fault isolation and graceful degradation;
- secure software and firmware updates.

The classical network must not be confused with the quantum computational fabric. Earth-scale physical extent creates latency, synchronization, and availability boundaries. A globally distributed system will require locality-aware computation and asynchronous coordination.

## 4. Experiment data and interpretation

The experiment takes starlight as its input and records the stream at every available stage. Each record must preserve the full chain:

```text
input state → optical/material observations → Hollow Core Fiber → unknown layers → ionic compute state → output state
```

The three required top-level state groups are:

- **input state** — source direction, timing, spectrum, intensity, polarization, phase/coherence where measurable, spatial and angular structure, correlations, and instrument conditions;
- **ionic compute state** — active chambers, addressing, control waveforms, fields, temperatures, operations, health data, pre-state, post-state, and error estimates;
- **output state** — raw and transformed signals, classified features, candidate interpretations, uncertainty, and artifact references.

The raw and intermediate measurements must be retained. Interpretation comes afterward. The first button-created experiment is:

```text
input:  starlight from a visible star/source marker
output: image/reconstruction of another world or the source space where the light was generated
```

The output is an observation to analyze. The model may visualize it as an image from another world, but that is not an assumed proof of another world or source location. Every physical or conceptual interface must have an explicit operation label: acquire/read, interface/read, reflect/angular-transform, guide/preserve, unknown-transform, read/compute, capture/route, or reconstruct/interpret. The complete field list and record structure are in [`EXPERIMENT-DATA.md`](EXPERIMENT-DATA.md).

## 5. Fundamental constraints

### 4.1 Causality and latency

Signals cannot coordinate distant qubits instantaneously. At planetary distances, propagation time is milliseconds to hundreds of milliseconds depending on path and medium. The design must specify which operations are local, which require classical communication, and which are impossible within a target error-correction cycle.

### 4.2 Thermal and power budget

For every scale estimate, track:

- optical input power;
- absorption and scattering losses;
- cryogenic cooling power;
- heat conducted through fibers, wiring, and supports;
- ionic-device drive power;
- classical decoding and networking power;
- maintenance and redundancy overhead.

A device count without a thermal budget is not an architecture.

### 4.3 Error correction

The specification must select candidate codes and map them to the physical interaction graph. It must quantify:

- physical error rates;
- measurement fidelity;
- leakage and correlated errors;
- crosstalk from neighboring optical channels;
- defect-induced errors;
- decoder latency;
- logical error rate at the target scale.

Herbertsmithite's collective quantum behavior is not by itself evidence that it can implement a universal, fault-tolerant quantum computer.

### 4.4 Addressability and observability

The system must demonstrate a path from a requested logical operation to:

1. a selected physical degree of freedom;
2. a calibrated control pulse or ionic action;
3. a measurement result;
4. an error estimate;
5. a repeatable logical operation.

The first decisive experiment is not building an Earth-scale array. It is a controlled, repeatable optical test of a small herbertsmithite element or array tile: illuminate it from multiple angles, measure the reflected/split output channels, and quantify wavelength, polarization, phase, angular acceptance, loss, crosstalk, and stability.

## 6. Research milestones

### M0 — terminology and literature baseline

- Define "ionic device," "laser input," "quantum module," and "Earth-scale."
- Build a source table separating demonstrated results, theoretical proposals, and project speculation.
- Record the relevant herbertsmithite composition, defect mechanisms, and experimental limitations.

### M1 — material and qubit characterization

- Obtain or synthesize a reproducible herbertsmithite sample or controlled analogue.
- Characterize impurity and substitution levels.
- Measure spin response over the required temperature and field ranges.
- Demonstrate a calibrated local control and readout experiment.

### M2 — photonic/ionic transduction

- Select at least two candidate ionic-device classes.
- Demonstrate optical-to-ionic and ionic-to-spin coupling, or prove why a different transducer is required.
- Measure crosstalk, latency, energy per operation, and thermal load.

### M3 — small fault-tolerant tile

- Define a physical interaction graph and error-correction code.
- Build a small tile with replicated control channels.
- Demonstrate randomized benchmarking, measurement fidelity, and a complete error budget.

### M4 — hierarchical scaling

- Replace independent controls with multiplexed photonic control.
- Demonstrate calibration and fault isolation across at least three hierarchy levels.
- Validate that scaling improves total system cost and heat load rather than merely moving complexity into the control plane.

### M5 — distributed planetary architecture model

- Simulate module placement, interconnects, timing, maintenance, and network partitions.
- Establish which computations remain local and which cross geographic boundaries.
- Produce a power, cooling, latency, materials, and repairability budget.

## 7. Immediate open questions

1. What exact optical mechanism makes herbertsmithite the mirror?
2. What does "from any direction" mean quantitatively: solid angle, numerical aperture, or angular tolerance?
3. What unknown layers are fabricated on top of the herbertsmithite mirror?
4. Are those layers optical, ionic, electronic, photonic, or another class entirely?
5. What are the wavelength, polarization, phase, loss, and crosstalk characteristics of the mirror and layers?
6. What exact physical meaning does "ionic device" have in this project?
7. Are the qubits copper spins, emergent spinons, trapped ions, or a hybrid?
8. What does a "laser input" count: an independent source, modulator, wavelength, waveguide, or addressable channel?
9. Is Earth-scale computation one coherent machine, a network of modules, or an Earth-sized support/control system?
10. What is the smallest multi-angle herbertsmithite-mirror experiment that could falsify the central mirror hypothesis?

## 8. Non-claims

This repository does not currently claim that:

- herbertsmithite is a working universal quantum computer;
- herbertsmithite has been demonstrated as the proposed wide-angle optical mirror;
- herbertsmithite can support trillion-scale addressability;
- ionic devices can control herbertsmithite spins or optical outputs;
- an Earth-sized coherent quantum state is physically or technologically feasible;
- a trillion-laser architecture is necessary;
- the source video proposes this complete architecture.

These are research questions. The project should prefer falsifiable experiments and quantitative budgets over scale rhetoric.

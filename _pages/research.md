---
title: Our science
subtitle:
description: An overview of research topics we are currently pursuing
featured_image: /assets/img/ill/Sather_Gate.jpeg
---

<!-- ## Scientific directions -->

Quantum science is dedicated to harnessing quantum phenomena at scale—to make them genuinely 
useful for science and technology. We share that drive, and we pursue a specific direction 
inspired by a lesson from classical systems: impactful technologies are never monolithic. From 
a computer motherboard to the Large Hadron Collider, performance comes from heterogeneous 
subsystems tightly interfaced by moving information across physical modules. Yet today, the 
"quantumness" of even the most advanced processors remains sealed inside vacuum and cryogenic 
enclosures—qubits exquisitely controlled, but fundamentally stationary. The next decisive leap 
will come from endowing quantum processors with genuinely quantum inputs and outputs: 
entanglement that can be generated on demand, routed with intent, and shared across distance 
and hardware boundaries.


<style>
@media (max-width: 767.98px) {
  .entanglement-figure img {
    width: 100vw;
    max-width: 100vw;
    margin-left: calc(-50vw + 50%);
    height: auto;
  }
}
</style>

<div class="entanglement-figure" style="text-align:center; margin: 4.5rem 0;">
  <img src="/assets/img/pages/EntanglementFactories.png"
       alt="Entanglement factories: short-distance quantum motherboard and long-distance networked entanglement"
       style="max-width: 100%; height: auto;" />
</div>


Our lab is dedicated to building **entanglement factories**—quantum systems that simultaneously 
perform high-fidelity local processing and generate, distribute, and receive entanglement through 
quantum input/output channels. We pursue this vision across two regimes: **short-distance 
entanglement factories** that interconnect heterogeneous modules within a machine, combining 
complementary quantum hardware into unified processors whose capabilities exceed any single 
platform; and **long-distance entanglement factories** that deliver deployable entanglement over 
kilometer-scale fiber links, transforming networked sensors and remote quantum nodes into a new 
class of scientific instrument—with reach into distributed quantum computing, long-baseline 
interferometry, and searches for signatures of dark matter and gravity.


<!-- <img src="/assets/img/pages/ApplicationsNetworks.png" alt="Future applications of distributed quantum systems" style="display: block; margin: 0 auto;" /> -->

---


## Our experimental efforts

In our group we work with multiple qubit platforms because the central challenge is getting fundamentally different quantum systems to *talk to each other*. Some of the systems we are working on right now are trapped neutral atoms, superconducting circuits and nanophotonics. In the past we have also worked on Silicon vacancy (SiV) defects in diamond nanophotonic cavities.

<h3 class="mt-5">Thrust 1: the quantum motherboard</h3>

<p>We build architectures that link superconducting circuits and neutral-atom arrays inside a cryogenic environment, combining ultrafast control and measurement with long-lived, programmable memory. We integrate superconducting (transmon) processors with neutral-atom arrays via mmWave interconnects, aiming for modular quantum machines. The atoms provide seconds-long coherence and reconfigurable connectivity, while the transmons supply sub-microsecond-scale gate speeds and rapid readout: together they form a hybrid platform that surpasses either system alone.</p>

<div class="row mt-4 mb-5">
  <div class="col-md-6 mb-4">
    <figure class="mb-0">
      <img src="/assets/img/pages/home-motherboard.jpg" class="img-fluid rounded" alt="Copper atom-trap assembly installed in the optical dilution refrigerator, with an inset of the rubidium MOT">
      <figcaption class="text-muted mt-2" style="font-size:0.85rem;">The apparatus today: the atom-trap assembly installed in our optical dilution refrigerator. Inset: the rubidium cloud trapped inside it.</figcaption>
    </figure>
  </div>
  <div class="col-md-6 mb-4">
    <figure class="mb-0">
      <img src="/assets/img/pages/QuantumMotherboard.jpg" class="img-fluid rounded" alt="Concept: a neutral-atom array as programmable quantum memory and a superconducting processor at 10 mK inside one dilution refrigerator, linked by millimeter-wave photons and a Bell-state measurement; atoms are loaded from an atom source outside the fridge">
      <figcaption class="text-muted mt-2" style="font-size:0.85rem;">The concept: a heterogeneous quantum motherboard. A neutral-atom array (programmable quantum memory) and a superconducting circuit (fast quantum processor) sit in one refrigerator and are entangled through millimeter-wave photons.</figcaption>
    </figure>
  </div>
</div>

<h3 class="mt-5">Thrust 2: long-distance entanglement factories</h3>

<p>We develop nanophotonic cavity interfaces to neutral-atom arrays that generate <strong>high-rate atom–photon entanglement</strong>, linking <strong>visible</strong> atomic photons to the <strong>telecom band</strong> for scalable, low-loss entanglement distribution over deployed fiber networks, while the atoms serve as robust local quantum nodes for storage, sensing and computation.</p>

<div class="row mt-4 mb-4">
  <div class="col-md-6 mb-4">
    <figure class="mb-0">
      <img src="/assets/img/pages/home-entanglement.jpg" class="img-fluid rounded" alt="The atom-nanophotonics vacuum chamber with a glowing rubidium cloud, with insets of a tweezer array and suspended nanobeam cavities">
      <figcaption class="text-muted mt-2" style="font-size:0.85rem;">The apparatus today: the atom-nanophotonics experiment. Insets: atoms in an optical tweezer array, and suspended nanobeam cavities.</figcaption>
    </figure>
  </div>
  <div class="col-md-6 mb-4">
    <figure class="mb-0">
      <img src="/assets/img/pages/RoomTempExperiment.jpg" class="img-fluid rounded" alt="Concept: an atom array coupled to an array of nanophotonic cavities on a chip, with photons collected into fibers">
      <figcaption class="text-muted mt-2" style="font-size:0.85rem;">The concept: an atom array coupled to nanophotonic cavities on a chip, with photons collected into optical fiber.</figcaption>
    </figure>
  </div>
</div>

---


## Tools

**Entanglement (as a routable resource)**

Over the past century, entanglement has evolved from a conceptual paradox into a practical resource for quantum science and technology. In our work, entanglement is not only something to create and observe—it is something to **generate on demand, route with intent, and share across distance and hardware boundaries**, turning nonclassical correlations into an operational capability rather than a strictly local phenomenon.

**Flying qubits (photons across bands)**

Scaling quantum interconnects requires flying qubits that carry quantum information between modules and across networks. Photons are the workhorse flying qubits, and we operate across regimes—from microwave (1–10 GHz) and mmWave (30–150 GHz, higher-frequency microwave photons) to optical (384 THz) and telecom (222 THz). Telecom photons are particularly robust for fiber links, traveling ~15 km at room temperature before losing half their intensity, compared with ~700 m for many optical wavelengths.

**Quantum interfaces and transduction**

Transferring quantum states between matter qubits and photonic channels is inherently fragile: quantum information cannot be copied, and loss or noise directly limits performance. We develop **coherent quantum interfaces**—including transduction when needed—to move states between platforms while preserving fidelity, enabling scalable networking and distributed architectures.

---
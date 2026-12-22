---
title: ""
description: Life in pictures
---

<style>
/* ── Justified gallery ────────────────────────────────────────────────
   Each figure's flex-grow equals its aspect ratio and its basis is 0,
   so widths within a row come out proportional to aspect ratio. Since
   height = width / aspect, every picture in a row lands at exactly the
   same height and the row fills the full width with no gaps.
   Set --ar on each figure to (pixel width / pixel height).
   Add a <figcaption> only where a label is wanted; it is optional. */
.jgal            { margin: 0 0 3.5rem; }
.jgal .jrow      { display: flex; flex-wrap: wrap; line-height: 0; }

.jgal figure {
  position: relative;
  margin: 0;
  min-width: 0;
  overflow: hidden;
  flex: var(--ar) 1 0;
  aspect-ratio: var(--ar);
}
.jgal figure img,
.jgal figure iframe {
  display: block;
  width: 100%;
  height: 100%;
  object-fit: cover;
  border: 0;
}

.jgal figcaption {
  position: absolute;
  left: 0; right: 0; bottom: 0;
  padding: 1.75rem 0.9rem 0.7rem;
  color: #fff;
  font-size: 0.85rem;
  line-height: 1.3;
  text-shadow: 0 1px 2px rgba(0,0,0,.5);
  background: linear-gradient(to top, rgba(0,0,0,.75), rgba(0,0,0,.35) 45%, rgba(0,0,0,0));
  pointer-events: none;   /* keeps the video controls clickable */
}

.jgal .jcredit {
  margin: 0;
  padding: 0.35rem 0.9rem;
  background: #111;
  color: #ddd;
  font-size: 0.8rem;
  line-height: 1.3;
  text-align: right;
}

.jgal .year {
  text-align: center;
  margin: 0 0 1.25rem;
}

@media (max-width: 767.98px) {
  .jgal figure   { flex: 1 1 50%; }
  /* very wide strips get a full row, with the label under the picture, not over it */
  .jgal figure.wide            { flex: 1 1 100%; aspect-ratio: auto; }
  .jgal figure.wide img        { height: auto; aspect-ratio: var(--ar); }
  .jgal figure.wide figcaption { position: static; background: #111; padding: 0.4rem 0.6rem; text-shadow: none; }
  /* rows marked keep stay on one line on phones, like on desktop */
  .jgal .jrow.keep figure            { flex: var(--ar) 1 0; aspect-ratio: var(--ar); }
  .jgal .jrow.keep figcaption        { font-size: 0.62rem; padding: 0.9rem 0.35rem 0.3rem; }
  /* a picture left alone at the end of a row should not tower over the rest */
  .jgal .jrow figure:last-child:nth-child(odd):not(.wide):not(:only-child) { aspect-ratio: 1.6; }
  .jgal figcaption { font-size: 0.75rem; padding: 1.25rem 0.6rem 0.5rem; }
}
</style>

<div class="row">
  <div class="col-md-8 mx-auto text-center mb-5">
    <p class="lead"> Lab in pictures </p>
  </div>
</div>

<div class="jgal">

  <p class="lead year"> 2026 </p>

  <div class="jrow">
    <figure class="wide" style="--ar: 8.3462">
      <img src="/assets/img/Gallery/2026/TweezerHybridLab-web.jpg" alt="HYBRID LAB, written in tweezers" loading="lazy" decoding="async">
      <figcaption>HYBRID LAB, written in tweezers</figcaption>
    </figure>
  </div>

  <div class="jrow keep">
    <figure style="--ar: 1.5294">
      <img src="/assets/img/Gallery/2026/TweezerTree-web.jpg" alt="Happy holidays from the atoms" loading="lazy" decoding="async">
      <figcaption>Happy holidays from the atoms</figcaption>
    </figure>
    <figure style="--ar: 1.5294">
      <img src="/assets/img/Gallery/2026/TweezerSmiley-web.jpg" alt="The atoms are happy" loading="lazy" decoding="async">
      <figcaption>The atoms are happy</figcaption>
    </figure>
    <figure style="--ar: 1.2865">
      <img src="/assets/img/Gallery/2026/MOTsignal-web.jpg" alt="Atoms imaged through the objective" loading="lazy" decoding="async">
      <figcaption>Atoms imaged through the objective</figcaption>
    </figure>
  </div>

  <div class="jrow">
    <figure class="wide" style="--ar: 5.0455">
      <img src="/assets/img/Gallery/2026/MOTtof-web.jpg" alt="Rb MOT inside the dilution fridge, expanding in time of flight" loading="lazy" decoding="async">
      <figcaption>Rb MOT inside the dilution fridge, expanding in time of flight</figcaption>
    </figure>
  </div>

  <div class="jrow">
    <figure style="--ar: 1.3333">
      <img src="/assets/img/Gallery/2026/CircuitPackage-web.jpg" alt="A superconducting circuit package with microwave connectors, seen through a window in the fridge" loading="lazy" decoding="async">
      <figcaption>Superconducting circuits</figcaption>
    </figure>
    <figure style="--ar: 0.7756">
      <img src="/assets/img/Gallery/2026/CircuitsFridge-web.jpg" alt="Microwave wiring and circuit packages mounted under the cold plate of the dilution fridge" loading="lazy" decoding="async">
      <figcaption>Microwave wiring in the fridge</figcaption>
    </figure>
  </div>

  <div class="jrow">
    <figure style="--ar: 1.3333">
      <img src="/assets/img/Gallery/2026/Tiramisu-web.jpg" alt="Tiramisu break" loading="lazy" decoding="async">
      <figcaption>Tiramisu break</figcaption>
    </figure>
    <figure style="--ar: 1.3333">
      <img src="/assets/img/Gallery/2026/hackathon2-web.jpg" alt="Lab hackathon" loading="lazy" decoding="async">
      <figcaption>Lab hackathon</figcaption>
    </figure>
  </div>

  <div class="jrow keep">
    <figure style="--ar: 1.1214">
      <img src="/assets/img/Gallery/2026/SuspendedNanobeams-web.jpg" alt="Suspended nanobeams" loading="lazy" decoding="async">
      <figcaption>Suspended nanobeams</figcaption>
    </figure>
    <figure style="--ar: 2.3901">
      <img src="/assets/img/Gallery/2026/NanobeamSEMs-web.jpg" alt="Electron micrographs of suspended nanobeam photonic crystal cavities" loading="lazy" decoding="async">
    </figure>
  </div>
  <p class="jcredit">Suspended nanobeam photonic crystal cavities. Images from Yu group</p>

  <div class="jrow">
    <figure style="--ar: 1.3333">
      <img src="/assets/img/Gallery/2026/MOTcelebration-web.jpg" alt="Celebrating the MOT" loading="lazy" decoding="async">
      <figcaption>Celebrating the MOT</figcaption>
    </figure>
    <figure style="--ar: 0.75">
      <img src="/assets/img/Gallery/2026/Atoms-web.jpg" alt="Atoms" loading="lazy" decoding="async">
      <figcaption>Atoms</figcaption>
    </figure>
    <figure style="--ar: 1.3333">
      <img src="/assets/img/Gallery/2026/atomGlow-web.jpg" alt="Atom glow" loading="lazy" decoding="async">
      <figcaption>Atom glow</figcaption>
    </figure>
    <figure style="--ar: 0.75">
      <img src="/assets/img/Gallery/2026/CavitySmall-web.jpg" alt="The cavity" loading="lazy" decoding="async">
      <figcaption>The cavity</figcaption>
    </figure>
    <figure style="--ar: 1.227">
      <img src="/assets/img/Gallery/2026/MOTgreen-web.jpg" alt="Through the infrared viewer" loading="lazy" decoding="async">
      <figcaption>Through the infrared viewer</figcaption>
    </figure>
    <figure style="--ar: 1.3333">
      <img src="/assets/img/Gallery/2026/roomtemp-web.jpg" alt="The atom-nanophotonics experiment" loading="lazy" decoding="async">
      <figcaption>The atom-nanophotonics experiment</figcaption>
    </figure>
  </div>

  <div class="jrow">
    <figure style="--ar: 0.7525">
      <img src="/assets/img/Gallery/2026/LunchLab-web.jpg" alt="Jupiter" loading="lazy" decoding="async">
      <figcaption>Jupiter</figcaption>
    </figure>
    <figure style="--ar: 1.3333">
      <img src="/assets/img/Gallery/2026/Kayaking3.jpg" alt="Lab kayaking trip" loading="lazy" decoding="async">
    </figure>
    <figure style="--ar: 0.7525">
      <img src="/assets/img/Gallery/2026/Kayaking2.jpg" alt="Lab kayaking trip" loading="lazy" decoding="async">
    </figure>
    <figure style="--ar: 0.7525">
      <img src="/assets/img/Gallery/2026/Kayaking1.jpg" alt="Lab kayaking trip" loading="lazy" decoding="async">
      <figcaption>Lab kayaking trip</figcaption>
    </figure>
  </div>

  <div class="jrow">
    <figure style="--ar: 0.75">
      <img src="/assets/img/Gallery/2026/CryoMOT-web.jpg" alt="The cryogenic MOT chamber" loading="lazy" decoding="async">
      <figcaption>The cryogenic MOT chamber</figcaption>
    </figure>
    <figure style="--ar: 2.0253">
      <img src="/assets/img/Gallery/2026/2DMot-web.jpg" alt="First 2D MOT" loading="lazy" decoding="async">
      <figcaption>First 2D MOT</figcaption>
    </figure>
    <figure style="--ar: 0.75">
      <img src="/assets/img/Gallery/2026/Installing2DMot-web.jpg" alt="Installing the 2D MOT" loading="lazy" decoding="async">
      <figcaption>Installing the 2D MOT</figcaption>
    </figure>
    <figure style="--ar: 1.3333">
      <img src="/assets/img/Gallery/2026/2dmotattachment-web.jpg" alt="Attaching the 2D MOT" loading="lazy" decoding="async">
      <figcaption>Attaching the 2D MOT</figcaption>
    </figure>
    <figure style="--ar: 0.75">
      <img src="/assets/img/Gallery/2026/2Dmotplastic-web.jpg" alt="2D MOT mock-up in the cryostat" loading="lazy" decoding="async">
      <figcaption>2D MOT mock-up in the cryostat</figcaption>
    </figure>
  </div>

  <p class="lead year" style="margin-top: 3rem;"> 2025 </p>

  <div class="jrow">
    <figure style="--ar: 1.7778">
      <iframe src="https://www.youtube.com/embed/p2RfcLvpRFw?rel=0" allowfullscreen title="Our custom optical dilution fridge"></iframe>
    </figure>
    <figure style="--ar: 0.75">
      <img src="/assets/img/Gallery/FridgeHana.jpg" alt="Fridge installation" loading="lazy" decoding="async">
      <figcaption>Our custom optical dilfridge is here — and now cold!</figcaption>
    </figure>
    <figure style="--ar: 0.75">
      <img src="/assets/img/Gallery/FridgeMireya.jpg" alt="Fridge installation" loading="lazy" decoding="async">
    </figure>
  </div>

  <div class="jrow">
    <figure style="--ar: 1.3281">
      <img src="/assets/img/Gallery/hiking5.JPG" alt="Hiking around campus" loading="lazy" decoding="async">
      <figcaption>Hiking around campus</figcaption>
    </figure>
    <figure style="--ar: 0.7529">
      <img src="/assets/img/Gallery/hiking2.JPG" alt="Hiking around campus" loading="lazy" decoding="async">
    </figure>
    <figure style="--ar: 0.7529">
      <img src="/assets/img/Gallery/hiking4.JPG" alt="Hiking around campus" loading="lazy" decoding="async">
    </figure>
  </div>

</div>

<div class="row">
  <div class="col-md-8 mx-auto text-center mb-5">
    <p class="lead"> Science in animations </p>
  </div>
</div>
<div class="row align-items-center">
  <div class="col-lg-4 col-md-6 mx-auto">
    <p>
      An illustration of the atomic ansemble trapped, cooled and loaded inside a hybrid optical and superconducting mm-wave cavity to mediate interactions between optical and mm-wave photons.
      Read more about our past work in Simon/Schuster labs in
      <a href="https://www.nature.com/articles/s41586-023-05740-2/" target="_blank">Nature</a>.
    </p>
  </div>
  <div class="col-lg-8 col-md-10 mx-auto">
    <div class="video-16x9">
      <iframe src="https://www.youtube.com/embed/o_HkvfIfO-I?rel=0" allowfullscreen></iframe>
    </div>
  </div>
</div>


---

<div class="row align-items-center">
  <div class="col-lg-4 col-md-6 mx-auto">
    <p>
      A structure of Silicon Vacancy defect inside of a diamond lattice. The key advantage of SiV defects is their inversion symmetry, which makes them first order insensitive to electric field. This insensitivity allows us to embed these vacancies inside of nanophotonic structures with minimal decoherence.
      Read more about networking experiments we did in the Lukin group in
      <a href="https://www.science.org/doi/full/10.1126/science.add9771?casa_token=3DXi_yX-yMIAAAAA%3AUc6Y4JZiQla99Fc6SwgDq6YkgLhZfj1_-XeR_zW_U_QhpWLwPvM1VmAWi1jEG3Vziyo8IFseX6Oo/" target="_blank">Science</a>.
    </p>
  </div>
  <div class="col-lg-8 col-md-10 mx-auto">
    <div class="video-16x9">
      <iframe src="https://www.youtube.com/embed/TnSx_zl9m4Y?rel=0" allowfullscreen></iframe>
    </div>
  </div>
</div>


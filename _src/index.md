---
title: Home
layout: base.njk
---

<header class="page-intro hero-split">
  <div class="hero-text">
    <p class="kicker">Gavin Redding &middot; DIGIT, Penn State Behrend</p>
    <h1>Hey, I'm Gavin.</h1>
    <p class="dek">This site is my IST 250 sandbox for Eleventy, islands, and a few front-end experiments &mdash; plus the Tech Issue Guide I built for DIGIT 400 on generative AI's hold on game art pipelines.</p>
  </div>
  <div class="img-placeholder hero-image" style="--ph-ratio: 4/3;">
    <svg class="ph-icon" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.5" aria-hidden="true">
      <rect x="3" y="3" width="18" height="18" rx="2"/>
      <circle cx="8.5" cy="8.5" r="1.5"/>
      <path d="M21 15l-5-5L5 21"/>
    </svg>
    <p>Add a photo here<br><span class="ph-hint">suggested: you, your setup, or a shot of your game project</span></p>
  </div>
</header>

<div class="card-grid">
  <a class="card reveal" href="guide.html">
    <div class="img-placeholder img-placeholder--compact" style="--ph-ratio: 16/9;">
      <svg class="ph-icon" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.5" aria-hidden="true">
        <rect x="3" y="3" width="18" height="18" rx="2"/>
        <circle cx="8.5" cy="8.5" r="1.5"/>
        <path d="M21 15l-5-5L5 21"/>
      </svg>
    </div>
    <h2>Tech Issue Guide &rarr;</h2>
    <p>Generative AI in game art pipelines: what's actually changing, who's upset about it, and what to do about it.</p>
  </a>
  <a class="card reveal" href="islands.html">
    <div class="img-placeholder img-placeholder--compact" style="--ph-ratio: 16/9;">
      <svg class="ph-icon" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.5" aria-hidden="true">
        <rect x="3" y="3" width="18" height="18" rx="2"/>
        <circle cx="8.5" cy="8.5" r="1.5"/>
        <path d="M21 15l-5-5L5 21"/>
      </svg>
    </div>
    <h2>Islands &rarr;</h2>
    <p>Petite-vue counters and a Three.js scene, lazy-loaded with @11ty/is-land so nothing ships until it's on screen.</p>
  </a>
  <a class="card reveal" href="gallery.html">
    <div class="img-placeholder img-placeholder--compact" style="--ph-ratio: 16/9;">
      <svg class="ph-icon" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.5" aria-hidden="true">
        <rect x="3" y="3" width="18" height="18" rx="2"/>
        <circle cx="8.5" cy="8.5" r="1.5"/>
        <path d="M21 15l-5-5L5 21"/>
      </svg>
    </div>
    <h2>Gallery &rarr;</h2>
    <p>A hand-built, filterable image gallery &mdash; every button and section written out by hand.</p>
  </a>
  <a class="card reveal" href="gallery-auto.html">
    <div class="img-placeholder img-placeholder--compact" style="--ph-ratio: 16/9;">
      <svg class="ph-icon" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.5" aria-hidden="true">
        <rect x="3" y="3" width="18" height="18" rx="2"/>
        <circle cx="8.5" cy="8.5" r="1.5"/>
        <path d="M21 15l-5-5L5 21"/>
      </svg>
    </div>
    <h2>Gallery (auto) &rarr;</h2>
    <p>The same gallery, rebuilt to generate itself from one JSON data file instead.</p>
  </a>
</div>

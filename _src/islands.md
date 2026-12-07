---
title: Islands
layout: base.njk
permalink: islands.html
---

<header class="page-intro">
  <p class="kicker">@11ty/is-land + petite-vue + Three.js</p>
  <h1>Islands</h1>
  <p class="dek">Each demo below ships zero JavaScript until it actually scrolls into view &mdash; that's the whole pitch of the islands architecture. Open your network tab and watch the JS load in as you scroll.</p>
</header>

<div class="img-placeholder reveal" style="--ph-ratio: 16/9;">
  <svg class="ph-icon" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.5" aria-hidden="true">
    <rect x="3" y="3" width="18" height="18" rx="2"/>
    <circle cx="8.5" cy="8.5" r="1.5"/>
    <path d="M21 15l-5-5L5 21"/>
  </svg>
  <p>Add a screenshot here<br><span class="ph-hint">suggested: your browser's network tab showing the lazy-loaded JS chunks</span></p>
</div>

<div class="island-demo reveal">
<h2>A petite-vue counter</h2>
<p class="demo-note">The smallest possible island: one reactive counter, hydrated only once it's visible.</p>

<is-land on:visible>

<div id="counter" v-scope="{ count: 0 }">
  <p>Count: <span v-text="count"></span></p>
  <button @click="count++">Add one</button>
</div>

<template data-island>
<script type="module">
  import { createApp } from './js/petite-vue.js'
  createApp().mount('#counter')
</script>
</template>

</is-land>
</div>

<div class="island-demo reveal">
<h2>Reusable counters</h2>
<p class="demo-note">Same component, two instances &mdash; proving the pattern scales without copy-pasting the logic.</p>

<is-land on:visible>

<div id="counters">
  <div v-scope="Counter({ initialCount: 5 })">
    <p>Count: <span v-text="count"></span></p>
    <button @click="increment">+</button>
  </div>
  <div v-scope="Counter({ initialCount: 20 })">
    <p>Count: <span v-text="count"></span></p>
    <button @click="increment">+</button>
  </div>
</div>

<template data-island>
<script type="module">
  import { createApp } from './js/petite-vue.js'
  function Counter(props) {
    return {
      count: props.initialCount,
      increment() { this.count++ }
    }
  }
  createApp({ Counter }).mount('#counters')
</script>
</template>

</is-land>
</div>

<div class="island-demo reveal">
<h2>Three.js scene</h2>
<p class="demo-note">A bundled Three.js scene that only loads once it's on screen, and cycles its own color while it spins &mdash; not on every page that happens to link here.</p>

<is-land on:visible>
<template data-island>
<div id="scene-container"></div>
<script type="module" src="js/threeScene.js"></script>
</template>
</is-land>
</div>

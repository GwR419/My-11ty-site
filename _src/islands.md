---
title: Islands
layout: base.njk
permalink: islands.html
---

<header class="page-intro">
  <h1>Islands</h1>
  <p class="dek">Each demo below ships zero JavaScript until it actually scrolls into view, which is the whole pitch of the islands architecture (built with <a href="https://github.com/11ty/is-land" target="_blank" rel="noopener">@11ty/is-land</a> and <a href="https://github.com/vuejs/petite-vue" target="_blank" rel="noopener">petite-vue</a>). Open your network tab and watch the JS load in as you scroll.</p>
</header>

<div class="network-shot">
  <img src="img/network-tab.png" alt="Network tab showing is-land.js, css, and the background image loading up front, with petite-vue.js and threeScene.js (highlighted) loading later after scrolling the islands into view.">
  <p class="img-caption">Real network data from this page. petite-vue.js and threeScene.js (highlighted) only show up once you scroll their islands into view.</p>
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
<p class="demo-note">Same component, two instances, proving the pattern scales without copy-pasting the logic.</p>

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
<p class="demo-note">A bundled <a href="https://threejs.org/" target="_blank" rel="noopener">Three.js</a> scene that only loads once it's on screen, and cycles its own color while it spins. It doesn't load on every page that happens to link here, just this one.</p>

<is-land on:visible>
<template data-island>
<div id="scene-container"></div>
<script type="module" src="js/threeScene.js"></script>
</template>
</is-land>
</div>

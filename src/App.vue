<script setup>
import FaceSeekWidget from "./components/FaceSeekWidget.vue";
const ref = import.meta.env.VITE_FACESEEK_REF || "YOURCODE";
</script>

<template>
  <main class="page">
    <h1>Your first image investigation</h1>
    <p>Course notes for tracing where a photo came from, using public tools and clear ethics.</p>
    <FaceSeekWidget kind="face" :ref-code="ref" />
    <p><small>Work on your own material or material provided for the course.</small></p>
  </main>
</template>

<style>
.page { max-width: 720px; margin: 2rem auto; padding: 0 1rem; font: 16px/1.6 system-ui, sans-serif; }
</style>

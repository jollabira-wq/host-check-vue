<script setup>
import FaceSeekWidget from "./components/FaceSeekWidget.vue";
const ref = import.meta.env.VITE_FACESEEK_REF || "YOURCODE";
</script>

<template>
  <main class="page">
    <h1>Real host, real home?</h1>
    <p>Fake hosts reuse profile photos. Run a check before paying outside the platform.</p>
    <FaceSeekWidget kind="face" :ref-code="ref" />
    <FaceSeekWidget kind="ai" :ref-code="ref" />
    <p><small>Pay only through the platform.</small></p>
  </main>
</template>

<style>
.page { max-width: 720px; margin: 2rem auto; padding: 0 1rem; font: 16px/1.6 system-ui, sans-serif; }
</style>

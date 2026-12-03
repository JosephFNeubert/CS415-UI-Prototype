<script setup lang="ts">
import { ref } from 'vue'

const isLabEnabled = ref(false)
</script>

<template>
  <button
    class="resilience-toggle"
    :class="{ 'is-lab-enabled': isLabEnabled }"
    type="button"
    role="switch"
    :aria-checked="isLabEnabled"
    aria-label="Resilience Test Lab Toggle"
    @click="isLabEnabled = !isLabEnabled"
  >
    <span class="resilience-toggle__option" :class="{ 'is-selected': !isLabEnabled }">
      Standard Mode
    </span>
    <span class="resilience-toggle__option" :class="{ 'is-selected': isLabEnabled }">
      Resilience Test Lab
    </span>
  </button>
</template>

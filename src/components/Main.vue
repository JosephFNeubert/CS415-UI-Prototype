<script setup lang="ts">
import { ref } from 'vue'
import MainContent from './MainContent.vue'
import TabGroup from './TabGroup.vue'

defineProps<{ activeMainTab: string }>()

const subtabs = [
  { id: 'overview', label: 'Overview' },
  { id: 'security-alerts', label: 'Security Alerts' },
  { id: 'sign-in-logs', label: 'Sign-In Logs' },
  { id: 'device-events', label: 'Device Events' },
]
const activeSubtab = ref('overview')
</script>

<template>
  <main class="main-panel" :data-active-main-tab="activeMainTab">
    <header class="top-bar">
      <button type="button" class="regenerate-button">Regenerate Report</button>
      <TabGroup
        v-model="activeSubtab"
        class="subtabs"
        :items="subtabs"
        variant="top"
        ariaLabel="Report subtabs"
      />
    </header>

    <MainContent :active-subtab="activeSubtab" />
  </main>
</template>

<script setup lang="ts">
import { ref } from 'vue'
import Main from './components/Main.vue'
import ResilienceToggle from './components/ResilienceToggle.vue'
import TabGroup from './components/TabGroup.vue'

const mainTabs = [
  { id: 'raw-data', label: 'Raw Data' },
  { id: 'executive-report', label: 'Executive & Analyst Report' },
  { id: 'capec-mitre', label: 'CAPEC / MITRE' },
  { id: 'kill-chain', label: 'Kill Chain View' },
  { id: 'evidence-locker', label: 'Evidence Locker' },
  { id: 'breach-timeline', label: 'Breach Timeline' },
  { id: 'machine-forensics', label: 'Infected Machine Forensics' },
]

const activeMainTab = ref('raw-data')
</script>

<template>
  <div class="breachlens-app">
    <aside class="sidebar" aria-label="BreachLens navigation">
      <div class="brand-section">
        <div class="brand">BreachLens</div>
      </div>

      <div class="incident-section">
        <div class="incident-selector" aria-label="Incident">
          <span>Incident</span>
          <img src="@/assets/figma-incident-chevron.png" alt="" />
        </div>
      </div>

      <ResilienceToggle />

      <TabGroup
        v-model="activeMainTab"
        class="main-tabs"
        :items="mainTabs"
        variant="sidebar"
        ariaLabel="Main tabs"
      />
    </aside>

    <Main :active-main-tab="activeMainTab" />
  </div>
</template>

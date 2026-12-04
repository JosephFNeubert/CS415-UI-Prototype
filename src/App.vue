<script setup lang="ts">
import { ref } from 'vue'
import {
  faClockRotateLeft,
  faDatabase,
  faDiagramProject,
  faFileLines,
  faFolderOpen,
  faLaptop,
  faShieldHalved,
} from '@fortawesome/free-solid-svg-icons'
import Main from './components/Main.vue'
import IncidentDropdown from './components/IncidentDropdown.vue'
import ResilienceToggle from './components/ResilienceToggle.vue'
import TabGroup from './components/TabGroup.vue'

const mainTabs = [
  { id: 'raw-data', label: 'Raw Data', icon: faDatabase },
  { id: 'executive-report', label: 'Executive & Analyst Report', icon: faFileLines },
  { id: 'capec-mitre', label: 'CAPEC / MITRE', icon: faShieldHalved },
  { id: 'kill-chain', label: 'Kill Chain View', icon: faDiagramProject },
  { id: 'evidence-locker', label: 'Evidence Locker', icon: faFolderOpen },
  { id: 'breach-timeline', label: 'Breach Timeline', icon: faClockRotateLeft },
  { id: 'machine-forensics', label: 'Infected Machine Forensics', icon: faLaptop },
]

const activeMainTab = ref('raw-data')
const selectedIncident = ref('Incident 1')
</script>

<template>
  <div class="breachlens-app">
    <aside class="sidebar" aria-label="BreachLens navigation">
      <div class="brand-section">
        <div class="brand">BreachLens</div>
      </div>

      <div class="incident-section">
        <IncidentDropdown v-model="selectedIncident" />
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

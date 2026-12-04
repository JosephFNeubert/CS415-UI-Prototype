<script setup lang="ts">
import { ref } from 'vue'
import { faArrowRotateLeft } from '@fortawesome/free-solid-svg-icons'
import { FontAwesomeIcon } from '@fortawesome/vue-fontawesome'
import MainContent from './MainContent.vue'
import MainContentDownloadable from './MainContentDownloadable.vue'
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
      <button type="button" class="regenerate-button">
        <FontAwesomeIcon :icon="faArrowRotateLeft" aria-hidden="true" />
        <span>Regenerate Report</span>
      </button>
      <TabGroup
        v-if="activeMainTab !== 'executive-report'"
        v-model="activeSubtab"
        class="subtabs"
        :items="subtabs"
        variant="top"
        ariaLabel="Report subtabs"
      />
    </header>

    <MainContentDownloadable v-if="activeMainTab === 'executive-report'" />
    <MainContent v-else :active-subtab="activeSubtab" />
  </main>
</template>

<script setup lang="ts">
defineProps<{ activeSubtab: string }>()

const metrics = [
  { label: 'Sign-In Attempts', value: '12' },
  { label: 'Alerts', value: '1' },
  { label: 'Devices Affected', value: '3' },
  { label: 'Time Until Security Alert', value: '02:42' },
  { label: 'Status', value: 'Breached' },
]

const incidentEvents = [
  { time: '2026/11/20 04:23:56:', message: 'Unauthorized sign-in attempt by user72.' },
  {
    time: '2026/11/20 04:26:38:',
    message: 'System flags unauthorized log-in and sends security alert.',
  },
]

const incidents = Array.from({ length: 3 }, (_, batch) =>
  incidentEvents.map((incident, index) => ({ ...incident, id: `${batch}-${index}` })),
).flat()
</script>

<template>
  <section class="main-content" :data-active-subtab="activeSubtab" aria-label="Main Content">
    <div class="kpi-row">
      <article v-for="metric in metrics" :key="metric.label" class="kpi-card">
        <div class="kpi-label">{{ metric.label }}</div>
        <div class="kpi-value-container">
          <p class="kpi-value">{{ metric.value }}</p>
        </div>
      </article>
    </div>

    <div class="visualization-row">
      <div class="visualization-card">Data Visualization</div>
      <div class="visualization-card">Data Visualization</div>
    </div>

    <section class="timeline-card" aria-labelledby="timeline-heading">
      <h1 id="timeline-heading">Summarized Breach Timeline</h1>
      <div class="incident-list" role="region" aria-label="Breach timeline entries" tabindex="0">
        <div v-for="incident in incidents" :key="incident.id" class="incident-entry">
          <strong>{{ incident.time }}</strong>
          <span>{{ incident.message }}</span>
        </div>
      </div>
    </section>
  </section>
</template>

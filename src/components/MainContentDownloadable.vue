<script setup lang="ts">
import { faFilePdf, faFileWord } from '@fortawesome/free-solid-svg-icons'
import { FontAwesomeIcon } from '@fortawesome/vue-fontawesome'
</script>

<template>
  <section class="main-content main-content-downloadable" aria-label="Main Content">
    <article class="downloadable-report" aria-labelledby="downloadable-report-heading">
      <header class="downloadable-report__header">
        <h1 id="downloadable-report-heading">Executive &amp; Analyst Report</h1>
      </header>

      <div class="downloadable-report__body">
        <p>Provider/Model used: OpenRouter/nvidia/nemotron-3.5-super-vl:free</p>
        <p>Executive Summary</p>
        <p>
          On 17 July 2024, a multi-stage compromise was identified in the vnevado.alpineskihouse.co
          Azure tenant. The intrusion began with a malicious URL click by user raphaelt (Nina Park),
          followed password spray activity, credential abuse, email inbox manipulation, business
          email compromise, lateral movement toward the avoriaz-sql1 server. Attackers leveraged
          anonymous IP addresses Amsterdam and Frankfurt to bypass standard sign-in controls and
          attempted to escalate privileges through the ESX Admins group. Immediate containment and
          long-term identity hardening are required prevent recurrence. On 17 July 2024, a
          multi-stage compromise was identified in the vnevado.alpineskihouse.co Azure tenant. The
          intrusion began with a malicious URL click by user raphaelt (Nina Park), followed password
          spray activity, credential abuse, email inbox manipulation, business email compromise,
          lateral movement toward the avoriaz-sql1 server. Attackers leveraged anonymous IP
          addresses Amsterdam and Frankfurt to bypass standard sign-in controls and attempted to
          escalate privileges through the ESX Admins group. Immediate containment and long-term
          identity hardening are required prevent recurrence. On 17 July 2024, a multi-stage
          compromise was identified in the vnevado.alpineskihouse.co Azure tenant. The intrusion
          began with a malicious URL click by user raphaelt (Nina Park), followed password spray
          activity, credential abuse, email inbox manipulation, business email compromise, lateral
          movement toward the avoriaz-sql1 server. Attackers leveraged anonymous IP addresses
          Amsterdam and Frankfurt to bypass standard sign-in controls and attempted to escalate
          privileges through the ESX Admins group. Immediate containment and long-term identity
          hardening are required prevent recurrence.
        </p>
      </div>
    </article>

    <div class="downloadable-report__actions" aria-label="Report download options">
      <button class="downloadable-report__button" type="button">
        <FontAwesomeIcon :icon="faFileWord" aria-hidden="true" />
        <span>Download Report as DOCX</span>
      </button>
      <button class="downloadable-report__button" type="button">
        <FontAwesomeIcon :icon="faFilePdf" aria-hidden="true" />
        <span>Download Report as PDF</span>
      </button>
    </div>
  </section>
</template>

<style scoped>
.downloadable-report {
  display: flex;
  width: 100%;
  height: 482px;
  flex: 0 0 482px;
  flex-direction: column;
  align-items: flex-start;
  gap: 16px;
  overflow: hidden;
  padding: 16px 0;
  border: 3px solid #000000;
  border-radius: 16px;
  background: #ffffff;
}

.downloadable-report__header {
  display: flex;
  flex: 0 0 auto;
  align-items: center;
  justify-content: center;
  padding: 0 10px;
}

.downloadable-report__header h1 {
  margin: 0;
  color: #000000;
  font-size: 1.5rem;
  font-weight: 600;
  line-height: 1.2;
}

.downloadable-report__body {
  width: 100%;
  flex: 1 1 auto;
  min-height: 0;
  padding: 0 20px;
  color: #000000;
  font-size: 1.25rem;
  font-weight: 400;
  line-height: 1.2;
  overflow-x: hidden;
  overflow-y: auto;
  scrollbar-color: rgba(23, 42, 64, 0.38) transparent;
  scrollbar-width: thin;
}

.downloadable-report__body::-webkit-scrollbar {
  width: 8px;
}

.downloadable-report__body::-webkit-scrollbar-track {
  background: transparent;
}

.downloadable-report__body::-webkit-scrollbar-thumb {
  border-radius: 8px;
  background: rgba(23, 42, 64, 0.38);
}

.downloadable-report__body p {
  margin: 0;
}

.downloadable-report__actions {
  display: flex;
  width: 100%;
  flex: 0 0 auto;
  align-items: center;
  justify-content: space-between;
  gap: 24px;
  padding: 0 100px;
}

.downloadable-report__button {
  display: flex;
  width: 550px;
  height: 90px;
  flex: 0 1 550px;
  align-items: center;
  justify-content: center;
  gap: 0.55em;
  padding: 12px;
  border: 3px solid #000000;
  border-radius: 24px;
  color: #000000;
  background: #90b7d7;
  font-size: 1.5rem;
  font-weight: 400;
  line-height: 1.2;
  white-space: nowrap;
  cursor: pointer;
  transition:
    background-color 130ms ease,
    filter 100ms ease;
}

.downloadable-report__button:hover {
  background: #a7c7e0;
}

.downloadable-report__button:active {
  background: #bad4e8;
}

.downloadable-report__button:focus-visible {
  outline: 3px solid #1687ff;
  outline-offset: 2px;
}

@media (max-width: 1450px) {
  .downloadable-report__actions {
    padding-right: 40px;
    padding-left: 40px;
  }
}

@media (max-width: 1080px) {
  .downloadable-report {
    height: auto;
    min-height: 360px;
    flex-basis: auto;
  }

  .downloadable-report__header h1 {
    font-size: 1.25rem;
  }

  .downloadable-report__body {
    font-size: 1rem;
  }

  .downloadable-report__actions {
    flex-wrap: wrap;
    justify-content: center;
    gap: 12px;
    padding: 0;
  }

  .downloadable-report__button {
    width: min(100%, 550px);
    height: 64px;
    flex: 1 1 100%;
    font-size: 1.125rem;
  }
}
</style>

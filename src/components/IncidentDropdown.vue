<script setup lang="ts">
import { ref } from 'vue'

defineProps<{
  modelValue: string
}>()

const emit = defineEmits<{
  'update:modelValue': [value: string]
}>()

const incidents = ['Incident 1', 'Incident 2', 'Incident 3']
const isOpen = ref(false)

function selectIncident(incident: string) {
  emit('update:modelValue', incident)
  isOpen.value = false
}
</script>

<template>
  <div class="incident-dropdown">
    <button
      class="incident-selector"
      type="button"
      role="combobox"
      aria-label="Select incident"
      aria-haspopup="listbox"
      :aria-expanded="isOpen"
      @click="isOpen = !isOpen"
      @keydown.esc="isOpen = false"
    >
      <span>{{ modelValue }}</span>
      <img src="@/assets/figma-incident-chevron.png" alt="" />
    </button>

    <div v-if="isOpen" class="incident-options" role="listbox" aria-label="Incidents">
      <button
        v-for="incident in incidents"
        :key="incident"
        class="incident-option"
        type="button"
        role="option"
        :aria-selected="modelValue === incident"
        @click="selectIncident(incident)"
      >
        {{ incident }}
      </button>
    </div>
  </div>
</template>

<style scoped>
.incident-dropdown {
  position: relative;
  z-index: 20;
  width: 100%;
}

.incident-selector {
  display: flex;
  width: 100%;
  height: 64px;
  align-items: center;
  justify-content: space-between;
  padding: 0 16px;
  border: 3px solid #000000;
  border-radius: 17px;
  color: #000000;
  background: #ffffff;
  font-size: 1.5rem;
  line-height: 1.1;
  text-align: left;
  cursor: pointer;
}

.incident-selector img {
  width: 36px;
  height: 36px;
  object-fit: contain;
}

.incident-options {
  position: absolute;
  top: 0;
  left: 100%;
  display: flex;
  min-width: 190px;
  flex-direction: column;
  overflow: hidden;
  border: 2px solid #000000;
  border-radius: 12px;
  background: #ffffff;
  box-shadow: 0 4px 12px rgb(0 0 0 / 20%);
}

.incident-option {
  min-height: 48px;
  padding: 10px 14px;
  border: 0;
  color: #101820;
  background: #ffffff;
  font-size: 1rem;
  text-align: left;
  cursor: pointer;
}

.incident-option + .incident-option {
  border-top: 1px solid #d7dce2;
}

.incident-option:hover,
.incident-option[aria-selected='true'] {
  background: #e8eef6;
}

.incident-selector:focus-visible,
.incident-option:focus-visible {
  outline: 3px solid #1687ff;
  outline-offset: -3px;
}

@media (max-width: 1080px) {
  .incident-selector {
    font-size: 1.25rem;
  }
}
</style>

<script setup lang="ts">
import type { IconDefinition } from '@fortawesome/fontawesome-svg-core'
import { FontAwesomeIcon } from '@fortawesome/vue-fontawesome'

interface TabItem {
  id: string
  label: string
  icon?: IconDefinition
}

withDefaults(
  defineProps<{
    items: TabItem[]
    modelValue: string
    variant: 'sidebar' | 'top'
    ariaLabel: string
  }>(),
  { variant: 'sidebar' },
)

const emit = defineEmits<{
  'update:modelValue': [value: string]
}>()
</script>

<template>
  <div class="tab-group" :class="`tab-group--${variant}`" role="tablist" :aria-label="ariaLabel">
    <button
      v-for="item in items"
      :key="item.id"
      class="tab-button"
      :class="[`tab-button--${variant}`, { 'is-active': modelValue === item.id }]"
      type="button"
      role="tab"
      :aria-selected="modelValue === item.id"
      @click="emit('update:modelValue', item.id)"
    >
      <FontAwesomeIcon v-if="item.icon" :icon="item.icon" class="tab-icon" aria-hidden="true" />
      <span>{{ item.label }}</span>
    </button>
  </div>
</template>

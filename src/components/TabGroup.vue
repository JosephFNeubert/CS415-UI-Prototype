<script setup lang="ts">
interface TabItem {
  id: string
  label: string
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
      {{ item.label }}
    </button>
  </div>
</template>

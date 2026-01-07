<template>
  <button 
    :class="[
      'btn',
      variantClass,
      sizeClass,
      { 'btn-disabled': disabled }
    ]"
    :disabled="disabled"
  >
    <slot />
  </button>
</template>

<script setup>
defineProps({
  variant: {
    type: String,
    default: 'primary',
    validator: (value) => [
      'primary', 'secondary', 'accent', 
      'ghost', 'link', 'outline', 'neutral'
    ].includes(value)
  },
  size: {
    type: String,
    default: 'md',
    validator: (value) => ['xs', 'sm', 'md', 'lg'].includes(value)
  },
  disabled: {
    type: Boolean,
    default: false
  }
});

const variantClass = computed(() => {
  return `btn-${props.variant}`;
});

const sizeClass = computed(() => {
  return `btn-${props.size}`;
});

const props = defineProps();
import { computed } from 'vue';
</script>
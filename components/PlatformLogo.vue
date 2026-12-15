<template>
  <img
    :src="variant === 'white' ? '/universe-logo-white.png' : '/universe-logo.png'"
    alt="UniVerse"
    class="w-auto shrink-0 object-contain select-none"
    draggable="false"
    decoding="async"
  />
</template>

<script setup lang="ts">
withDefaults(
  defineProps<{
    variant?: 'brand' | 'white';
  }>(),
  { variant: 'brand' },
);
</script>

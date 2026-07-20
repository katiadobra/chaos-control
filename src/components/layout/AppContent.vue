<script setup lang="ts">
import ContentCarousel from './ContentCarousel.vue'
</script>

<template>
  <!-- Scrollable content column on mobile; normal grid cell on md+ -->
  <main class="p-6 bg-zinc-50 overflow-y-auto md:overflow-y-visible overflow-x-hidden">
    <div class="max-w-6xl mx-auto space-y-6">

      <!-- Top Row (Calendar Placeholder) -->
      <div class="h-20 bg-zinc-200 rounded-2xl"></div>

      <!-- Main Hero Block -->
      <div class="h-80 bg-zinc-900 rounded-3xl"></div>

      <!-- Full-width Middle Block -->
      <div class="h-24 bg-zinc-200 rounded-2xl"></div>

      <ContentCarousel />

      <!-- Main Hero Block -->
      <div class="h-80 bg-zinc-900 rounded-3xl"></div>

      <!-- Full-width Middle Block -->
      <div class="h-24 bg-zinc-200 rounded-2xl"></div>

    </div>
  </main>
</template>

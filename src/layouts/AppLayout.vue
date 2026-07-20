<script setup lang="ts">
import AppSidebar from '../components/layout/AppSidebar.vue'
import AppHeader from '../components/layout/AppHeader.vue'
import AppContent from '../components/layout/AppContent.vue'
</script>

<template>
  <!--
    Main Grid Container:
    - Default (mobile): Fixed full-viewport height layout (h-[100dvh] + overflow-hidden).
    - md+: Standard layout, height adapts to content.
    Each region below owns its appearance; placement in the grid is set here.
  -->
  <div class="grid h-[100dvh] grid-cols-1 md:h-auto md:min-h-dvh md:grid-cols-[260px_1fr] bg-zinc-100">
    <AppSidebar class="order-3 md:order-1 md:row-span-2 md:sticky md:top-0 md:h-screen" />
    <AppHeader class="order-1 md:order-2 md:sticky md:top-0 md:z-10" />
    <AppContent class="order-2 md:order-3" />
  </div>
</template>

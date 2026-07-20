<script setup lang="ts"></script>

<template>
  <!-- Bottom nav on mobile, sidebar on md+ (placement set by parent grid) -->
  <nav class="bg-zinc-950 p-4">
    <div class="h-16 md:h-32 bg-zinc-900 rounded-xl mb-4 hidden md:block"></div>
    <div class="grid grid-cols-5 md:grid-cols-1 gap-2">
      <div class="h-12 bg-zinc-900 rounded-xl"></div>
      <div class="h-12 bg-zinc-900 rounded-xl"></div>
      <div class="h-12 bg-zinc-900 rounded-xl"></div>
      <div class="h-12 bg-zinc-900 rounded-xl"></div>
      <div class="h-12 bg-zinc-900 rounded-xl"></div>
    </div>
  </nav>
</template>

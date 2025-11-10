<template>
  <div class="bg-white rounded-2xl shadow-lg overflow-hidden p-6 md:p-8 animate-pulse">
    <!-- Header Skeleton -->
    <div class="flex items-center space-x-4 mb-6">
      <div class="w-12 h-12 rounded-xl bg-gray-200"></div>
      <div class="h-6 bg-gray-200 rounded w-3/4"></div>
    </div>

    <!-- Content Skeleton -->
    <div class="space-y-3">
      <div class="h-4 bg-gray-200 rounded w-full"></div>
      <div class="h-4 bg-gray-200 rounded w-5/6"></div>
      <div class="h-4 bg-gray-200 rounded w-4/6"></div>
      <div class="h-4 bg-gray-200 rounded w-full"></div>
      <div class="h-4 bg-gray-200 rounded w-3/4"></div>
    </div>
  </div>
</template>

<script setup lang="ts">
// Pure presentation component - no logic needed
</script>
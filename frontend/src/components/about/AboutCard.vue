<template>
  <article
    class="group bg-white rounded-2xl shadow-lg overflow-hidden transition-all duration-300 hover:shadow-2xl hover:-translate-y-1"
    :class="cardClass"
  >
    <div class="p-6 md:p-8">
      <!-- Card Header -->
      <div class="flex items-center space-x-4 mb-6" :class="{ 'justify-start': !card.fullWidth }">
        <div
          class="w-12 h-12 rounded-xl flex-shrink-0 flex items-center justify-center transition-colors"
          :class="iconColorClass"
        >
          <component :is="getIconComponent" class="h-6 w-6" />
        </div>
        <h2 class="text-2xl font-bold text-gray-900">{{ card.title }}</h2>
      </div>

      <!-- Card Content -->
      <div
        class="prose text-gray-600"
        :class="{ 'max-w-none': card.fullWidth }"
        v-html="card.content"
      />
    </div>
  </article>
</template>

<script setup lang="ts">
import { computed } from 'vue';

interface AboutCard {
  id: string;
  icon: string;
  title: string;
  content: string;
  color: string;
  fullWidth: boolean;
}

interface Props {
  card: AboutCard;
}

const props = defineProps<Props>();

// Computed properties
const cardClass = computed(() => ({
  'md:col-span-2 lg:col-span-3': props.card.fullWidth
}));

const iconColorClass = computed(() => {
  const colorMap = {
    blue: 'bg-blue-50 text-blue-600 group-hover:bg-blue-100',
    indigo: 'bg-indigo-50 text-indigo-600 group-hover:bg-indigo-100',
    amber: 'bg-amber-50 text-amber-600 group-hover:bg-amber-100',
    emerald: 'bg-emerald-50 text-emerald-600 group-hover:bg-emerald-100',
    purple: 'bg-purple-50 text-purple-600 group-hover:bg-purple-100'
  };
  return colorMap[props.card.color as keyof typeof colorMap] || colorMap.blue;
});

const getIconComponent = computed(() => {
  const icons = {
    target: TargetIcon,
    eye: EyeIcon,
    document: DocumentIcon,
    users: UsersIcon,
    structure: StructureIcon
  };
  return icons[props.card.icon as keyof typeof icons] || DocumentIcon;
});

// Icons (you can extract these to a separate file)
const TargetIcon = {
  template: `
    <svg xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24" stroke="currentColor">
      <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9 12l2 2 4-4m5.618-4.016A11.955 11.955 0 0112 2.944a11.955 11.955 0 01-8.618 3.04A12.02 12.02 0 003 9c0 5.591 3.824 10.29 9 11.622 5.176-1.332 9-6.03 9-11.622 0-1.042-.133-2.052-.382-3.016z" />
    </svg>
  `
};

const EyeIcon = {
  template: `
    <svg xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24" stroke="currentColor">
      <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M15 12a3 3 0 11-6 0 3 3 0 016 0z" />
      <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M2.458 12C3.732 7.943 7.523 5 12 5c4.478 0 8.268 2.943 9.542 7-1.274 4.057-5.064 7-9.542 7-4.477 0-8.268-2.943-9.542-7z" />
    </svg>
  `
};

const DocumentIcon = {
  template: `
    <svg xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24" stroke="currentColor">
      <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M19 11H5m14 0a2 2 0 012 2v6a2 2 0 01-2 2H5a2 2 0 01-2-2v-6a2 2 0 012-2m14 0V9a2 2 0 00-2-2M5 11V9a2 2 0 012-2m0 0V5a2 2 0 012-2h6a2 2 0 012 2v2M7 7h10" />
    </svg>
  `
};

const UsersIcon = {
  template: `
    <svg xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24" stroke="currentColor">
      <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M17 20h5v-2a3 3 0 00-5.356-1.857M17 20H7m10 0v-2c0-.656-.126-1.283-.356-1.857M7 20H2v-2a3 3 0 015.356-1.857M7 20v-2c0-.656.126-1.283.356-1.857m0 0a5.002 5.002 0 019.288 0M15 7a3 3 0 11-6 0 3 3 0 016 0zm6 3a2 2 0 11-4 0 2 2 0 014 0zM7 10a2 2 0 11-4 0 2 2 0 014 0z" />
    </svg>
  `
};

const StructureIcon = {
  template: `
    <svg xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24" stroke="currentColor">
      <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M19 21V5a2 2 0 00-2-2H7a2 2 0 00-2 2v16m14 0h2m-2 0h-5m-9 0H3m2 0h5M9 7h1m-1 4h1m4-4h1m-1 4h1m-5 10v-5a1 1 0 011-1h2a1 1 0 011 1v5m-4 0h4" />
    </svg>
  `
};
</script>
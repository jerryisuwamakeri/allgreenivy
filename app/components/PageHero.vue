<template>
  <section class="relative pt-32 pb-20 overflow-hidden bg-slate-50 dark:bg-slate-950 transition-colors duration-300">
    <div class="absolute inset-0 pointer-events-none">
      <div class="absolute top-0 right-0 w-[500px] h-[500px] bg-primary-500/10 dark:bg-primary-500/5 rounded-full blur-[100px]"></div>
      <div class="absolute bottom-0 left-0 w-[400px] h-[400px] bg-blue-500/5 rounded-full blur-[100px]"></div>
    </div>
    <div class="container mx-auto px-6 relative z-10 text-center">
      <h1 class="text-4xl md:text-5xl font-bold text-slate-900 dark:text-white mb-6">{{ title }}</h1>
      <p v-if="description" class="text-lg text-slate-600 dark:text-slate-400 max-w-2xl mx-auto">{{ description }}</p>
    </div>
  </section>
</template>

<script setup>
defineProps({
  title: String,
  description: String
})
</script>

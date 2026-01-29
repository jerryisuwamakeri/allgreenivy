<template>
  <div class="group relative overflow-hidden rounded-3xl bg-white dark:bg-slate-900 border border-slate-200 dark:border-white/5 hover:border-primary-500/30 hover:shadow-xl dark:hover:shadow-none transition-all duration-500">
    <div class="absolute inset-0 bg-gradient-to-b from-transparent to-white/90 dark:to-slate-950/90 z-10 pointer-events-none"></div>
    
    <!-- Project Image -->
    <div class="h-64 w-full bg-slate-100 dark:bg-slate-800 relative overflow-hidden">
       <img v-if="image" :src="image" :alt="title" class="w-full h-full object-cover group-hover:scale-105 transition-transform duration-700" />
       <div v-else class="absolute inset-0 flex items-center justify-center text-slate-300 dark:text-slate-700 bg-slate-100 dark:bg-slate-800 group-hover:scale-105 transition-transform duration-700">
         <FolderOpen class="w-16 h-16 opacity-20" />
       </div>
    </div>

    <div class="relative z-20 p-8 -mt-20">
      <div class="w-12 h-12 bg-primary-600 rounded-xl flex items-center justify-center mb-6 shadow-lg shadow-primary-500/20 group-hover:bg-primary-500 transition-colors">
        <component :is="icon" class="w-6 h-6 text-white" />
      </div>
      
      <h3 class="text-2xl font-bold text-slate-900 dark:text-white mb-3">{{ title }}</h3>
      <p class="text-slate-600 dark:text-slate-400 mb-6 leading-relaxed line-clamp-3">
        {{ description }}
      </p>
      
      <div class="flex items-center text-primary-600 dark:text-primary-400 font-medium text-sm group-hover:text-primary-500 dark:group-hover:text-primary-300 transition-colors cursor-pointer">
        Learn more <ArrowRight class="w-4 h-4 ml-2 group-hover:translate-x-1 transition-transform" />
      </div>
    </div>
  </div>
</template>

<script setup>
import { FolderOpen, ArrowRight } from 'lucide-vue-next'

defineProps({
  title: String,
  description: String,
  icon: Object,
  image: String
})
</script>

<template>
  <section class="py-20 bg-slate-50 dark:bg-slate-900/30 transition-colors duration-300">
    <div class="container mx-auto px-6">
      <div class="text-center max-w-2xl mx-auto mb-16">
        <h2 class="text-primary-500 font-semibold tracking-wide uppercase text-sm mb-3">Core Values</h2>
        <h3 class="text-3xl font-bold text-slate-900 dark:text-white">What Drives Us</h3>
      </div>
      
      <div class="grid sm:grid-cols-2 lg:grid-cols-3 gap-6 max-w-5xl mx-auto">
        <div v-for="(value, index) in values" :key="index" class="p-6 bg-white dark:bg-slate-950 border border-slate-200 dark:border-white/5 rounded-xl text-center hover:bg-slate-50 dark:hover:bg-white/5 transition-colors">
          <div class="inline-flex p-3 rounded-full bg-primary-500/10 text-primary-500 mb-4">
            <component :is="value.icon" class="w-6 h-6" />
          </div>
          <h4 class="text-lg font-semibold text-slate-900 dark:text-white mb-2">{{ value.title }}</h4>
        </div>
      </div>
    </div>
  </section>
</template>

<script setup>
import { Leaf, RefreshCw, Users, Heart, Globe } from 'lucide-vue-next'

const values = [
  { title: 'Sustainability', icon: Leaf },
  { title: 'Circular Innovation', icon: RefreshCw },
  { title: 'Economic Inclusion', icon: Users },
  { title: 'Women’s Leadership', icon: Heart },
  { title: 'Environmental Responsibility', icon: Globe },
]
</script>

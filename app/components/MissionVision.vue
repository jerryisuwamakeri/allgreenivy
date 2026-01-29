<template>
  <section class="py-20 bg-white dark:bg-slate-950 transition-colors duration-300">
    <div class="container mx-auto px-6">
      <div class="grid md:grid-cols-2 gap-8">
        <div class="p-10 rounded-3xl bg-slate-50 dark:bg-slate-900 border border-slate-200 dark:border-white/5 hover:border-primary-500/30 transition-colors">
          <div class="w-12 h-12 bg-primary-500/10 rounded-xl flex items-center justify-center mb-6">
            <Target class="w-6 h-6 text-primary-500" />
          </div>
          <h3 class="text-2xl font-bold text-slate-900 dark:text-white mb-4">Our Mission</h3>
          <p class="text-slate-600 dark:text-slate-400 leading-relaxed text-lg">
            To develop sustainable materials and biodegradable products from agricultural waste that reduce environmental impact and create equitable value for communities.
          </p>
        </div>

        <div class="p-10 rounded-3xl bg-slate-50 dark:bg-slate-900 border border-slate-200 dark:border-white/5 hover:border-primary-500/30 transition-colors">
          <div class="w-12 h-12 bg-blue-500/10 rounded-xl flex items-center justify-center mb-6">
            <Eye class="w-6 h-6 text-blue-500" />
          </div>
          <h3 class="text-2xl font-bold text-slate-900 dark:text-white mb-4">Our Vision</h3>
          <p class="text-slate-600 dark:text-slate-400 leading-relaxed text-lg">
            To be a leading African cleantech organisation driving circular economy solutions that scale across industries.
          </p>
        </div>
      </div>
    </div>
  </section>
</template>

<script setup>
import { Target, Eye } from 'lucide-vue-next'
</script>

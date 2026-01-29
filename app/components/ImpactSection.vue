<template>
  <section id="impact" class="py-20 md:py-32 bg-slate-50 dark:bg-slate-950 relative overflow-hidden transition-colors duration-300">
    <!-- Decorative background elements -->
    <div class="absolute top-0 right-0 w-1/3 h-full bg-gradient-to-l from-primary-100/50 dark:from-primary-900/10 to-transparent pointer-events-none"></div>

    <div class="container mx-auto px-6 relative z-10">
      <div class="max-w-3xl mb-16">
        <h2 class="text-primary-600 dark:text-primary-500 font-semibold tracking-wide uppercase text-sm mb-3">Our Impact</h2>
        <h3 class="text-3xl md:text-4xl font-bold text-slate-900 dark:text-white mb-6">Creating Value for Communities and the Planet</h3>
        <p class="text-slate-600 dark:text-slate-400 text-lg leading-relaxed">
          We bridge environmental responsibility with social benefit, contributing to cleaner ecosystems and inclusive growth.
        </p>
      </div>

      <div class="grid md:grid-cols-2 lg:grid-cols-4 gap-6">
        <div class="p-6 rounded-2xl bg-white dark:bg-slate-900 border border-slate-200 dark:border-white/5 hover:border-primary-500/30 hover:shadow-lg transition-all group">
          <div class="text-primary-600 dark:text-primary-500 mb-4 group-hover:scale-110 transition-transform duration-300">
            <Trash2 class="w-8 h-8" />
          </div>
          <h4 class="text-lg font-bold text-slate-900 dark:text-white mb-3">Waste Reduction</h4>
          <p class="text-sm text-slate-600 dark:text-slate-400">
            Turning agricultural by-products into useful materials, reducing landfill waste and environmental pollution.
          </p>
        </div>

        <div class="p-6 rounded-2xl bg-white dark:bg-slate-900 border border-slate-200 dark:border-white/5 hover:border-primary-500/30 hover:shadow-lg transition-all group">
          <div class="text-primary-600 dark:text-primary-500 mb-4 group-hover:scale-110 transition-transform duration-300">
            <RefreshCw class="w-8 h-8" />
          </div>
          <h4 class="text-lg font-bold text-slate-900 dark:text-white mb-3">Circular Economy</h4>
          <p class="text-sm text-slate-600 dark:text-slate-400">
            Promoting recycling and regenerative production models that keep resources in use for longer.
          </p>
        </div>

        <div class="p-6 rounded-2xl bg-white dark:bg-slate-900 border border-slate-200 dark:border-white/5 hover:border-primary-500/30 hover:shadow-lg transition-all group">
          <div class="text-primary-600 dark:text-primary-500 mb-4 group-hover:scale-110 transition-transform duration-300">
            <Users class="w-8 h-8" />
          </div>
          <h4 class="text-lg font-bold text-slate-900 dark:text-white mb-3">Economic Inclusion</h4>
          <p class="text-sm text-slate-600 dark:text-slate-400">
            Supporting women’s cooperatives and smallholder farmers by creating value from their agricultural waste.
          </p>
        </div>

        <div class="p-6 rounded-2xl bg-white dark:bg-slate-900 border border-slate-200 dark:border-white/5 hover:border-primary-500/30 hover:shadow-lg transition-all group">
          <div class="text-primary-600 dark:text-primary-500 mb-4 group-hover:scale-110 transition-transform duration-300">
            <Briefcase class="w-8 h-8" />
          </div>
          <h4 class="text-lg font-bold text-slate-900 dark:text-white mb-3">Job Creation</h4>
          <p class="text-sm text-slate-600 dark:text-slate-400">
            Empowering local communities through skills development and sustainable employment opportunities.
          </p>
        </div>
      </div>
    </div>
  </section>
</template>

<script setup>
import { Trash2, RefreshCw, Users, Briefcase } from 'lucide-vue-next'
</script>

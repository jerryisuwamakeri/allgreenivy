<template>
  <section class="py-20 bg-primary-50 dark:bg-primary-900/10 border-y border-slate-200 dark:border-white/5 transition-colors duration-300">
    <div class="container mx-auto px-6 text-center">
      <h2 class="text-primary-600 dark:text-primary-400 font-semibold tracking-wide uppercase text-sm mb-3">Achievements</h2>
      <h3 class="text-3xl md:text-4xl font-bold text-slate-900 dark:text-white mb-12">Recognised for National & Global Innovation</h3>

      <div class="max-w-4xl mx-auto bg-white dark:bg-slate-900/50 rounded-3xl border border-primary-200 dark:border-primary-500/20 p-8 md:p-12 relative overflow-hidden shadow-xl dark:shadow-none">
        <div class="absolute top-0 right-0 w-32 h-32 bg-primary-500/10 blur-[50px] rounded-full"></div>
        <div class="absolute bottom-0 left-0 w-32 h-32 bg-primary-500/10 blur-[50px] rounded-full"></div>

        <div class="relative z-10 flex flex-col md:flex-row items-center gap-8 md:gap-12">
          <div class="shrink-0">
            <div class="w-24 h-24 rounded-full bg-gradient-to-br from-yellow-400 to-yellow-600 flex items-center justify-center shadow-lg shadow-yellow-500/20">
              <Trophy class="w-10 h-10 text-white" />
            </div>
          </div>
          
          <div class="text-left flex-1">
            <h4 class="text-2xl font-bold text-slate-900 dark:text-white mb-2">National Winner – GCIP Nigeria 2025</h4>
            <p class="text-primary-600 dark:text-primary-400 font-medium mb-4">$15,000 Award-Winning Cleantech Innovation</p>
            <p class="text-slate-600 dark:text-slate-300 text-sm leading-relaxed">
              Allgreen Ivy Limited was named national winner at the 3rd Global Cleantech Innovation Programme (GCIP) Nigeria, securing the top prize at the 2025 National Forum. We also won the <span class="text-slate-900 dark:text-white font-semibold">Best Female-Led Startup</span> award.
            </p>
          </div>
        </div>
      </div>
    </div>
  </section>
</template>

<script setup>
import { Trophy } from 'lucide-vue-next'
</script>

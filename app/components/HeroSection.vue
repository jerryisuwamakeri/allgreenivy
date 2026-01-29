<template>
  <section class="relative pt-32 pb-20 md:pt-48 md:pb-32 overflow-hidden bg-slate-50 dark:bg-slate-950 transition-colors duration-300">
    <!-- Background Image with Overlay -->
    <div class="absolute inset-0 z-0">
      <img src="https://images.unsplash.com/photo-1542601906990-b4d3fb7d5b43?auto=format&fit=crop&q=80" alt="Sustainable Background" class="w-full h-full object-cover opacity-10 dark:opacity-20" />
      <div class="absolute inset-0 bg-gradient-to-b from-slate-50/80 via-slate-50/50 to-slate-50 dark:from-slate-950/80 dark:via-slate-950/50 dark:to-slate-950"></div>
    </div>

    <!-- Background Effects -->
    <div class="absolute top-0 left-1/2 -translate-x-1/2 w-full h-full max-w-7xl pointer-events-none z-0">
      <div class="absolute top-20 right-0 w-[500px] h-[500px] bg-primary-500/10 rounded-full blur-[100px]"></div>
      <div class="absolute bottom-0 left-0 w-[400px] h-[400px] bg-blue-500/5 rounded-full blur-[100px]"></div>
    </div>

    <div class="container mx-auto px-6 relative z-10">
      <div class="max-w-4xl mx-auto text-center">
        
        <h1 class="text-4xl md:text-6xl lg:text-7xl font-bold tracking-tight text-slate-900 dark:text-white mb-8 leading-tight">
          Turning Agricultural Waste into <span class="text-transparent bg-clip-text bg-gradient-to-r from-primary-600 to-primary-400 dark:from-primary-400 dark:to-primary-200">Sustainable Products</span>
        </h1>
        
        <p class="text-lg md:text-xl text-slate-600 dark:text-slate-400 mb-10 leading-relaxed max-w-2xl mx-auto">
          Allgreen Ivy Limited is a Nigerian cleantech enterprise pioneering sustainable materials derived from agricultural by-products. We transform low-value waste into biodegradable consumer goods and eco-materials.
        </p>
        
        <div class="flex flex-col sm:flex-row items-center justify-center gap-4">
          <NuxtLink to="/contact" class="w-full sm:w-auto px-8 py-4 bg-primary-600 hover:bg-primary-700 dark:bg-primary-600 dark:hover:bg-primary-500 text-white font-semibold rounded-full transition-all flex items-center justify-center gap-2 group shadow-lg shadow-primary-500/20">
            Partner With Us
            <ArrowRight class="w-4 h-4 group-hover:translate-x-1 transition-transform" />
          </NuxtLink>
          <NuxtLink to="/about" class="w-full sm:w-auto px-8 py-4 bg-white hover:bg-slate-50 dark:bg-white/5 dark:hover:bg-white/10 border border-slate-200 dark:border-white/10 text-slate-700 dark:text-white font-semibold rounded-full transition-all backdrop-blur-sm shadow-sm">
            Learn More
          </NuxtLink>
        </div>
      </div>
    </div>
  </section>
</template>

<script setup>
import { ArrowRight } from 'lucide-vue-next'
</script>

<template>
  <section class="py-16 bg-slate-950 border-y border-white/5">
    <div class="container mx-auto px-6">
      <p class="text-center text-slate-500 text-sm font-medium uppercase tracking-wider mb-8">Trusted by Global Partners & Institutions</p>
      
      <div class="flex flex-wrap justify-center items-center gap-12 md:gap-20 opacity-50 grayscale hover:grayscale-0 transition-all duration-500">
        <!-- Placeholder Logos using Text/Icons for now -->
        <div class="flex items-center space-x-2 group cursor-pointer">
          <Globe class="w-8 h-8 text-white group-hover:text-primary-500 transition-colors" />
          <span class="text-xl font-bold text-white group-hover:text-primary-500 transition-colors">GCIP</span>
        </div>
        <div class="flex items-center space-x-2 group cursor-pointer">
          <Building2 class="w-8 h-8 text-white group-hover:text-primary-500 transition-colors" />
          <span class="text-xl font-bold text-white group-hover:text-primary-500 transition-colors">UNIDO</span>
        </div>
        <div class="flex items-center space-x-2 group cursor-pointer">
          <Sprout class="w-8 h-8 text-white group-hover:text-primary-500 transition-colors" />
          <span class="text-xl font-bold text-white group-hover:text-primary-500 transition-colors">CleanTech</span>
        </div>
        <div class="flex items-center space-x-2 group cursor-pointer">
          <Briefcase class="w-8 h-8 text-white group-hover:text-primary-500 transition-colors" />
          <span class="text-xl font-bold text-white group-hover:text-primary-500 transition-colors">InnovateNG</span>
        </div>
      </div>
    </div>
  </section>
</template>

<script setup>
import { Globe, Building2, Sprout, Briefcase } from 'lucide-vue-next'
</script>

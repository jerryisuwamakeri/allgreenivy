<template>
  <section class="py-20 bg-slate-50 dark:bg-slate-900/30 transition-colors duration-300">
    <div class="container mx-auto px-6">
      <div class="grid md:grid-cols-2 gap-12 items-center">
        <div class="relative">
          <div class="aspect-square rounded-2xl bg-slate-100 dark:bg-slate-800 border border-slate-200 dark:border-white/5 overflow-hidden group">
            <img src="~/assets/lydia.jpg" alt="Lydia Ekpong Thompson" class="w-full h-full object-cover group-hover:scale-105 transition-transform duration-700" />
          </div>
          <div class="absolute -bottom-6 -right-6 bg-white dark:bg-slate-950 border border-slate-200 dark:border-white/10 p-6 rounded-xl shadow-lg dark:shadow-xl max-w-xs transition-colors duration-300">
             <p class="text-primary-500 font-bold text-lg">Lydia Ekpong Thompson</p>
             <p class="text-slate-500 dark:text-slate-400 text-sm">Founder & CEO</p>
          </div>
        </div>
        
        <div>
          <h2 class="text-primary-500 font-semibold tracking-wide uppercase text-sm mb-3">Our Story</h2>
          <h3 class="text-3xl font-bold text-slate-900 dark:text-white mb-6">Rooted in Community & Innovation</h3>
          <div class="space-y-6 text-slate-600 dark:text-slate-400 leading-relaxed">
            <p>
              Allgreen Ivy was founded with a mission to convert agricultural waste into high-value sustainable materials that protect the environment and benefit communities.
            </p>
            <p>
              Through innovation, collaboration, and purposeful design, we have created a model that supports both ecological health and economic inclusion.
            </p>
            <p>
              Our founder, <strong class="text-slate-900 dark:text-white">Lydia Ekpong Thompson</strong>, leads with a vision to expand the company’s reach and impact while maintaining strong roots in community-centric and environmentally responsible practices.
            </p>
          </div>
        </div>
      </div>
    </div>
  </section>
</template>

<script setup>
import { User } from 'lucide-vue-next'
</script>

<template>
  <section id="products" class="py-20 md:py-32 bg-slate-50 dark:bg-slate-900/50 transition-colors duration-300">
    <div class="container mx-auto px-6">
      <div class="text-center max-w-3xl mx-auto mb-16">
        <h2 class="text-primary-600 dark:text-primary-500 font-semibold tracking-wide uppercase text-sm mb-3">What We Create</h2>
        <h3 class="text-3xl md:text-4xl font-bold text-slate-900 dark:text-white mb-6">Biodegradable Products & Sustainable Materials</h3>
        <p class="text-slate-600 dark:text-slate-400">
          Our product portfolio reflects our commitment to sustainable living and circular production.
        </p>
      </div>

      <div class="grid md:grid-cols-3 gap-8 mb-20">
        <NuxtLink to="/projects" class="bg-white dark:bg-slate-950 border border-slate-200 dark:border-white/5 rounded-2xl overflow-hidden hover:shadow-xl hover:border-primary-500/30 transition-all duration-300 group flex flex-col">
          <div class="h-48 overflow-hidden relative">
            <img src="~/assets/personal-care.avif" alt="Personal Care" class="w-full h-full object-cover group-hover:scale-110 transition-transform duration-700" />
            <div class="absolute inset-0 bg-gradient-to-t from-slate-900/80 to-transparent opacity-60"></div>
            <div class="absolute bottom-4 left-4">
              <div class="w-10 h-10 bg-white/10 backdrop-blur-md rounded-lg flex items-center justify-center">
                <Heart class="w-5 h-5 text-white" />
              </div>
            </div>
          </div>
          <div class="p-8 flex-1 flex flex-col">
            <h4 class="text-xl font-semibold text-slate-900 dark:text-white mb-3">Personal Care</h4>
            <p class="text-slate-600 dark:text-slate-400 leading-relaxed mb-4 flex-1">
              Biodegradable sanitary and personal care products made from natural agricultural fibres, designed for safety and comfort.
            </p>
            <span class="text-primary-600 dark:text-primary-500 text-sm font-medium flex items-center group-hover:underline mt-auto">
              View Project <ArrowRight class="w-4 h-4 ml-1" />
            </span>
          </div>
        </NuxtLink>

        <NuxtLink to="/projects" class="bg-white dark:bg-slate-950 border border-slate-200 dark:border-white/5 rounded-2xl overflow-hidden hover:shadow-xl hover:border-primary-500/30 transition-all duration-300 group flex flex-col">
          <div class="h-48 overflow-hidden relative">
            <img src="~/assets/Bio-materials.avif" alt="Bio-Materials" class="w-full h-full object-cover group-hover:scale-110 transition-transform duration-700" />
            <div class="absolute inset-0 bg-gradient-to-t from-slate-900/80 to-transparent opacity-60"></div>
            <div class="absolute bottom-4 left-4">
              <div class="w-10 h-10 bg-white/10 backdrop-blur-md rounded-lg flex items-center justify-center">
                <Package class="w-5 h-5 text-white" />
              </div>
            </div>
          </div>
          <div class="p-8 flex-1 flex flex-col">
            <h4 class="text-xl font-semibold text-slate-900 dark:text-white mb-3">Bio-Materials</h4>
            <p class="text-slate-600 dark:text-slate-400 leading-relaxed mb-4 flex-1">
              Bio-derived materials for packaging, absorbents, and eco-friendly consumer goods that replace harmful synthetics.
            </p>
            <span class="text-primary-600 dark:text-primary-500 text-sm font-medium flex items-center group-hover:underline mt-auto">
              View Project <ArrowRight class="w-4 h-4 ml-1" />
            </span>
          </div>
        </NuxtLink>

        <NuxtLink to="/projects" class="bg-white dark:bg-slate-950 border border-slate-200 dark:border-white/5 rounded-2xl overflow-hidden hover:shadow-xl hover:border-primary-500/30 transition-all duration-300 group flex flex-col">
          <div class="h-48 overflow-hidden relative">
            <img src="~/assets/sustainable-solutions.jpg" alt="Sustainable Solutions" class="w-full h-full object-cover group-hover:scale-110 transition-transform duration-700" />
            <div class="absolute inset-0 bg-gradient-to-t from-slate-900/80 to-transparent opacity-60"></div>
            <div class="absolute bottom-4 left-4">
              <div class="w-10 h-10 bg-white/10 backdrop-blur-md rounded-lg flex items-center justify-center">
                <Sprout class="w-5 h-5 text-white" />
              </div>
            </div>
          </div>
          <div class="p-8 flex-1 flex flex-col">
            <h4 class="text-xl font-semibold text-slate-900 dark:text-white mb-3">Sustainable Solutions</h4>
            <p class="text-slate-600 dark:text-slate-400 leading-relaxed mb-4 flex-1">
              Scalable solutions that can replace conventional materials used in everyday products, advancing the circular economy.
            </p>
            <span class="text-primary-600 dark:text-primary-500 text-sm font-medium flex items-center group-hover:underline mt-auto">
              View Project <ArrowRight class="w-4 h-4 ml-1" />
            </span>
          </div>
        </NuxtLink>
      </div>

      <div class="bg-white dark:bg-slate-950 rounded-3xl p-8 md:p-12 border border-slate-200 dark:border-white/5 shadow-lg dark:shadow-none transition-colors duration-300">
        <h4 class="text-2xl font-bold text-slate-900 dark:text-white mb-8 text-center">Our Design Priorities</h4>
        <div class="grid sm:grid-cols-2 lg:grid-cols-4 gap-8">
          <div class="flex flex-col items-center text-center group">
            <div class="mb-4 p-3 bg-primary-50 dark:bg-white/5 rounded-full text-primary-600 dark:text-primary-400 group-hover:scale-110 transition-transform">
              <Footprints class="w-6 h-6" />
            </div>
            <h5 class="text-slate-900 dark:text-white font-medium mb-2">Reduced Footprint</h5>
            <p class="text-sm text-slate-600 dark:text-slate-400">Minimizing environmental impact at every stage.</p>
          </div>
          <div class="flex flex-col items-center text-center group">
            <div class="mb-4 p-3 bg-primary-50 dark:bg-white/5 rounded-full text-primary-600 dark:text-primary-400 group-hover:scale-110 transition-transform">
              <ShieldCheck class="w-6 h-6" />
            </div>
            <h5 class="text-slate-900 dark:text-white font-medium mb-2">Safe Experience</h5>
            <p class="text-sm text-slate-600 dark:text-slate-400">Prioritizing user safety and comfort.</p>
          </div>
          <div class="flex flex-col items-center text-center group">
            <div class="mb-4 p-3 bg-primary-50 dark:bg-white/5 rounded-full text-primary-600 dark:text-primary-400 group-hover:scale-110 transition-transform">
              <TrendingDown class="w-6 h-6" />
            </div>
            <h5 class="text-slate-900 dark:text-white font-medium mb-2">Cost-Effective</h5>
            <p class="text-sm text-slate-600 dark:text-slate-400">Accessible solutions for wider adoption.</p>
          </div>
          <div class="flex flex-col items-center text-center group">
            <div class="mb-4 p-3 bg-primary-50 dark:bg-white/5 rounded-full text-primary-600 dark:text-primary-400 group-hover:scale-110 transition-transform">
              <Maximize class="w-6 h-6" />
            </div>
            <h5 class="text-slate-900 dark:text-white font-medium mb-2">Scalability</h5>
            <p class="text-sm text-slate-600 dark:text-slate-400">Adaptable for future categories and growth.</p>
          </div>
        </div>
      </div>
    </div>
  </section>
</template>

<script setup>
import { Heart, Package, Sprout, Footprints, ShieldCheck, TrendingDown, Maximize, ArrowRight } from 'lucide-vue-next'
</script>

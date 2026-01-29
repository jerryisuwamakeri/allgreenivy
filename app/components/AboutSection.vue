<template>
  <section id="about" class="py-20 md:py-32 bg-white dark:bg-slate-950 relative transition-colors duration-300">
    <div class="container mx-auto px-6">
      <div class="grid md:grid-cols-2 gap-16 items-center mb-16">
        <div>
          <h2 class="text-primary-600 dark:text-primary-500 font-semibold tracking-wide uppercase text-sm mb-3">Who We Are</h2>
          <h3 class="text-3xl md:text-4xl font-bold text-slate-900 dark:text-white mb-6">A Circular Innovation Company</h3>
          <div class="space-y-6 text-slate-600 dark:text-slate-400 leading-relaxed">
            <p>
              We are a <strong class="text-slate-900 dark:text-white">female-led cleantech company</strong> focused on repurposing agricultural waste—such as banana fibres, maize cobs, and other biomass—into sustainable materials and products.
            </p>
            <p>
              Our approach creates value from what would otherwise be discarded, supporting local farmers and women’s cooperatives while advancing resource-efficient manufacturing.
            </p>
            <p>
              We operate at the intersection of <span class="text-primary-600 dark:text-primary-400">waste management</span>, <span class="text-primary-600 dark:text-primary-400">sustainability</span>, and <span class="text-primary-600 dark:text-primary-400">product innovation</span>, expanding our impact into multiple sectors.
            </p>
            <div class="pt-4">
              <NuxtLink to="/about" class="text-primary-600 dark:text-primary-500 font-semibold hover:text-primary-500 dark:hover:text-primary-400 transition-colors inline-flex items-center group">
                Read Our Story <ArrowRight class="w-4 h-4 ml-2 group-hover:translate-x-1 transition-transform" />
              </NuxtLink>
            </div>
          </div>
        </div>
        
        <div class="relative">
          <div class="aspect-square md:aspect-[4/3] rounded-3xl overflow-hidden shadow-2xl">
            <img src="https://images.unsplash.com/photo-1596778402284-8398c7b09521?auto=format&fit=crop&q=80" alt="Sustainable Materials" class="w-full h-full object-cover hover:scale-105 transition-transform duration-700" />
          </div>
          <!-- Decorative element -->
          <div class="absolute -bottom-6 -left-6 w-24 h-24 bg-primary-100 dark:bg-primary-900/30 rounded-full blur-2xl -z-10"></div>
          <div class="absolute -top-6 -right-6 w-32 h-32 bg-blue-100 dark:bg-blue-900/20 rounded-full blur-2xl -z-10"></div>
        </div>
      </div>
      
      <!-- Features Grid -->
      <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-6">
        <div class="p-6 bg-slate-50 dark:bg-white/5 border border-slate-200 dark:border-white/10 rounded-2xl hover:shadow-lg transition-all duration-300 group">
          <Leaf class="w-8 h-8 text-primary-600 dark:text-primary-500 mb-4 group-hover:scale-110 transition-transform" />
          <h4 class="text-lg font-semibold text-slate-900 dark:text-white mb-2">Eco-Friendly</h4>
          <p class="text-sm text-slate-600 dark:text-slate-400">Reducing environmental footprint through circular design.</p>
        </div>
        <div class="p-6 bg-slate-50 dark:bg-white/5 border border-slate-200 dark:border-white/10 rounded-2xl hover:shadow-lg transition-all duration-300 group">
          <Users class="w-8 h-8 text-primary-600 dark:text-primary-500 mb-4 group-hover:scale-110 transition-transform" />
          <h4 class="text-lg font-semibold text-slate-900 dark:text-white mb-2">Community</h4>
          <p class="text-sm text-slate-600 dark:text-slate-400">Supporting women's cooperatives and local farmers.</p>
        </div>
        <div class="p-6 bg-slate-50 dark:bg-white/5 border border-slate-200 dark:border-white/10 rounded-2xl hover:shadow-lg transition-all duration-300 group">
          <Recycle class="w-8 h-8 text-primary-600 dark:text-primary-500 mb-4 group-hover:scale-110 transition-transform" />
          <h4 class="text-lg font-semibold text-slate-900 dark:text-white mb-2">Circular</h4>
          <p class="text-sm text-slate-600 dark:text-slate-400">Transforming waste into high-value resources.</p>
        </div>
        <div class="p-6 bg-slate-50 dark:bg-white/5 border border-slate-200 dark:border-white/10 rounded-2xl hover:shadow-lg transition-all duration-300 group">
          <Lightbulb class="w-8 h-8 text-primary-600 dark:text-primary-500 mb-4 group-hover:scale-110 transition-transform" />
          <h4 class="text-lg font-semibold text-slate-900 dark:text-white mb-2">Innovation</h4>
          <p class="text-sm text-slate-600 dark:text-slate-400">Pioneering new materials for a better future.</p>
        </div>
      </div>
    </div>
  </section>
</template>

<script setup>
import { Leaf, Users, Recycle, Lightbulb, ArrowRight } from 'lucide-vue-next'
</script>

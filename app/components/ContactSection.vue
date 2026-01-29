<template>
  <section id="contact" class="py-20 md:py-32 relative bg-slate-50 dark:bg-slate-950 transition-colors duration-300">
    <div class="container mx-auto px-6">
      <div class="max-w-4xl mx-auto text-center">
        <h2 class="text-primary-500 font-semibold tracking-wide uppercase text-sm mb-3">Contact Us</h2>
        <h3 class="text-3xl md:text-4xl font-bold text-slate-900 dark:text-white mb-6">Get in Touch</h3>
        <p class="text-slate-600 dark:text-slate-400 mb-12 max-w-2xl mx-auto">
          We welcome partnerships, collaborations, and investment opportunities to expand sustainable solutions.
        </p>

        <div class="grid md:grid-cols-3 gap-8">
          <div class="flex flex-col items-center space-y-4 p-6 bg-white dark:bg-slate-900 rounded-2xl border border-slate-200 dark:border-white/5 shadow-lg dark:shadow-none hover:border-primary-500/30 transition-all duration-300 group">
            <div class="w-14 h-14 rounded-full bg-slate-100 dark:bg-white/5 flex items-center justify-center group-hover:scale-110 transition-transform duration-300">
              <Mail class="w-6 h-6 text-primary-500" />
            </div>
            <div>
              <h4 class="text-slate-900 dark:text-white font-medium mb-1">Email</h4>
              <a href="mailto:info@allgreenivy.com" class="text-slate-600 dark:text-slate-400 hover:text-primary-600 dark:hover:text-primary-400 transition-colors">info@allgreenivy.com</a>
            </div>
          </div>

          <div class="flex flex-col items-center space-y-4 p-6 bg-white dark:bg-slate-900 rounded-2xl border border-slate-200 dark:border-white/5 shadow-lg dark:shadow-none hover:border-primary-500/30 transition-all duration-300 group">
            <div class="w-14 h-14 rounded-full bg-slate-100 dark:bg-white/5 flex items-center justify-center group-hover:scale-110 transition-transform duration-300">
              <Phone class="w-6 h-6 text-primary-500" />
            </div>
            <div>
              <h4 class="text-slate-900 dark:text-white font-medium mb-1">Phone</h4>
              <a href="tel:+2349157748730" class="text-slate-600 dark:text-slate-400 hover:text-primary-600 dark:hover:text-primary-400 transition-colors">+234 915 774 8730</a>
            </div>
          </div>

          <div class="flex flex-col items-center space-y-4 p-6 bg-white dark:bg-slate-900 rounded-2xl border border-slate-200 dark:border-white/5 shadow-lg dark:shadow-none hover:border-primary-500/30 transition-all duration-300 group">
            <div class="w-14 h-14 rounded-full bg-slate-100 dark:bg-white/5 flex items-center justify-center group-hover:scale-110 transition-transform duration-300">
              <MapPin class="w-6 h-6 text-primary-500" />
            </div>
            <div>
              <h4 class="text-slate-900 dark:text-white font-medium mb-1">Location</h4>
              <p class="text-slate-600 dark:text-slate-400">Ibadan, Oyo State, NG</p>
            </div>
          </div>
        </div>
      </div>
    </div>
  </section>
</template>

<script setup>
import { Mail, Phone, MapPin } from 'lucide-vue-next'
</script>

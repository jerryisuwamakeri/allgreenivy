<template>
  <nav class="fixed top-0 left-0 right-0 z-50 bg-white/80 dark:bg-slate-950/80 backdrop-blur-md border-b border-slate-200 dark:border-white/5 transition-colors duration-300">
    <div class="container mx-auto px-6 h-20 flex items-center justify-between">
      <NuxtLink to="/" class="text-2xl font-bold tracking-tight">
        <span class="text-slate-900 dark:text-white">Allgreen</span><span class="text-primary-500">Ivy</span>
      </NuxtLink>
      
      <div class="hidden md:flex items-center space-x-8">
        <NuxtLink to="/" class="text-sm font-medium text-slate-600 dark:text-slate-300 hover:text-primary-600 dark:hover:text-primary-400 transition-colors">Home</NuxtLink>
        <NuxtLink to="/about" class="text-sm font-medium text-slate-600 dark:text-slate-300 hover:text-primary-600 dark:hover:text-primary-400 transition-colors">About Us</NuxtLink>
        <NuxtLink to="/projects" class="text-sm font-medium text-slate-600 dark:text-slate-300 hover:text-primary-600 dark:hover:text-primary-400 transition-colors">Projects</NuxtLink>
        <NuxtLink to="/faqs" class="text-sm font-medium text-slate-600 dark:text-slate-300 hover:text-primary-600 dark:hover:text-primary-400 transition-colors">FAQs</NuxtLink>
        <NuxtLink to="/contact" class="text-sm font-medium text-slate-600 dark:text-slate-300 hover:text-primary-600 dark:hover:text-primary-400 transition-colors">Contact</NuxtLink>
        <ThemeToggle />
      </div>

      <!-- Mobile Menu Button -->
      <div class="flex items-center gap-4 md:hidden">
        <ThemeToggle />
        <button @click="isOpen = !isOpen" class="text-slate-900 dark:text-white focus:outline-none">
          <Menu v-if="!isOpen" class="w-6 h-6" />
          <X v-else class="w-6 h-6" />
        </button>
      </div>
    </div>

    <!-- Mobile Menu -->
    <div v-show="isOpen" class="md:hidden bg-white/95 dark:bg-slate-950/95 backdrop-blur-xl border-b border-slate-200 dark:border-white/5 absolute top-20 left-0 w-full p-6 flex flex-col space-y-4 shadow-2xl transition-colors duration-300">
      <NuxtLink to="/" @click="isOpen = false" class="text-base font-medium text-slate-600 dark:text-slate-300 hover:text-primary-600 dark:hover:text-primary-400 transition-colors">Home</NuxtLink>
      <NuxtLink to="/about" @click="isOpen = false" class="text-base font-medium text-slate-600 dark:text-slate-300 hover:text-primary-600 dark:hover:text-primary-400 transition-colors">About Us</NuxtLink>
      <NuxtLink to="/projects" @click="isOpen = false" class="text-base font-medium text-slate-600 dark:text-slate-300 hover:text-primary-600 dark:hover:text-primary-400 transition-colors">Projects</NuxtLink>
      <NuxtLink to="/faqs" @click="isOpen = false" class="text-base font-medium text-slate-600 dark:text-slate-300 hover:text-primary-600 dark:hover:text-primary-400 transition-colors">FAQs</NuxtLink>
      <NuxtLink to="/contact" @click="isOpen = false" class="text-base font-medium text-slate-600 dark:text-slate-300 hover:text-primary-600 dark:hover:text-primary-400 transition-colors">Contact</NuxtLink>
    </div>
  </nav>
</template>

<script setup>
import { ref } from 'vue'
import { Menu, X } from 'lucide-vue-next'

const isOpen = ref(false)
</script>

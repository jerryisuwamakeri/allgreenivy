<template>
  <footer class="bg-slate-50 dark:bg-slate-950 border-t border-slate-200 dark:border-white/5 py-12 transition-colors duration-300">
    <div class="container mx-auto px-6">
      <div class="flex flex-col md:flex-row justify-between items-center">
        <div class="mb-4 md:mb-0">
          <span class="text-xl font-bold text-slate-900 dark:text-white">Allgreen</span><span class="text-xl font-bold text-primary-500">Ivy</span>
          <p class="text-slate-600 dark:text-slate-500 text-sm mt-2">Ibadan, Oyo State, NG</p>
          <p class="text-slate-600 dark:text-slate-500 text-sm mt-1">© {{ new Date().getFullYear() }} Allgreen Ivy Limited. All rights reserved.</p>
        </div>
        <div class="flex space-x-6">
          <NuxtLink to="/privacy-policy" class="text-slate-600 dark:text-slate-500 hover:text-primary-600 dark:hover:text-white transition-colors">Privacy Policy</NuxtLink>
          <NuxtLink to="/terms-of-service" class="text-slate-600 dark:text-slate-500 hover:text-primary-600 dark:hover:text-white transition-colors">Terms of Service</NuxtLink>
        </div>
      </div>
    </div>
  </footer>
</template>

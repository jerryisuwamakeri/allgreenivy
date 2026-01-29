<template>
  <section class="py-20 bg-slate-900/30">
    <div class="container mx-auto px-6 max-w-4xl">
      <h2 class="text-3xl font-bold text-white text-center mb-12">Frequently Asked Questions</h2>
      
      <div class="space-y-4">
        <div v-for="(faq, index) in faqs" :key="index" class="bg-slate-950 border border-white/5 rounded-2xl overflow-hidden">
          <button @click="toggle(index)" class="w-full px-6 py-4 text-left flex items-center justify-between hover:bg-white/5 transition-colors">
            <span class="font-medium text-white">{{ faq.question }}</span>
            <span class="text-primary-500 transform transition-transform duration-200" :class="{ 'rotate-180': isOpen === index }">
              <ChevronDown class="w-5 h-5" />
            </span>
          </button>
          <div v-show="isOpen === index" class="px-6 pb-6 text-slate-400 text-sm leading-relaxed border-t border-white/5 pt-4">
            {{ faq.answer }}
          </div>
        </div>
      </div>
    </div>
  </section>
</template>

<script setup>
import { ref } from 'vue'
import { ChevronDown } from 'lucide-vue-next'

const isOpen = ref(0)

const toggle = (index) => {
  isOpen.value = isOpen.value === index ? -1 : index
}

const faqs = [
  {
    question: "What does Allgreen Ivy do?",
    answer: "We transform agricultural waste into biodegradable products and sustainable materials that reduce environmental harm and support local value chains."
  },
  {
    question: "Are Allgreen Ivy’s products safe?",
    answer: "Yes. Our products use natural, biodegradable materials designed for safety, comfort, and environmental responsibility."
  },
  {
    question: "Is Allgreen Ivy only about sanitary products?",
    answer: "Sanitary products are a flagship application. However, our material innovations extend to broader sustainable categories."
  },
  {
    question: "Who can work with Allgreen Ivy?",
    answer: "Investors, NGOs, distributors, manufacturers, and sustainability partners can collaborate with us to scale impact."
  }
]
</script>

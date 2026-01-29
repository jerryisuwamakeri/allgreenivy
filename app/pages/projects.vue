<template>
  <div>
    <PageHero 
      title="Our Projects" 
      description="Innovative solutions transforming agricultural waste into value for a sustainable future."
    />
    
    <section class="py-20 bg-slate-50 dark:bg-slate-950 transition-colors duration-300">
      <div class="container mx-auto px-6">
        <div class="grid md:grid-cols-2 gap-8 max-w-6xl mx-auto">
          <ProjectCard 
            v-for="(project, index) in projects" 
            :key="index"
            v-bind="project"
          />
        </div>
      </div>
    </section>

    <CtaSection />
  </div>
</template>

<script setup>
import { Heart, Globe, Sprout, Recycle } from 'lucide-vue-next'
import ProjectCard from '~/components/ProjectCard.vue'
import terrarvadeImg from '~/assets/terrarvade.jpg'
import agrocyclehubImg from '~/assets/Agrocyclehub.avif'
import allgreenplanetImg from '~/assets/Allgreenplanet.jpeg'
import agripallyImg from '~/assets/Agripally.jpg'

const projects = [
  {
    title: 'Terravade Care Pads',
    description: 'Eco-friendly, biodegradable sanitary pads made from natural agricultural fibres. Designed to provide safe, comfortable, and sustainable menstrual care while reducing plastic waste.',
    icon: Heart,
    image: terrarvadeImg
  },
  {
    title: 'Allgreenplanet',
    description: 'A comprehensive sustainability platform driving environmental awareness and connecting eco-conscious consumers with green innovations and practices.',
    icon: Globe,
    image: allgreenplanetImg
  },
  {
    title: 'Agripally',
    description: 'Empowering smallholder farmers through a digital ecosystem that provides access to resources, market connections, and sustainable farming techniques.',
    icon: Sprout,
    image: agripallyImg
  },
  {
    title: 'Agrocyclehub',
    description: 'Our central waste processing facility where agricultural by-products are collected, sorted, and transformed into high-value raw materials for manufacturing.',
    icon: Recycle,
    image: agrocyclehubImg
  }
]
</script>

<template>
  <div class="app bg-white dark:bg-gray-900 transition-colors duration-300">
    <!-- Background Decorativo -->
    <div class="fixed inset-0 bg-gradient-radial bg-noise pointer-events-none dark:opacity-50"></div>
    
    <!-- Conteúdo -->
    <div class="relative z-10">
      <Navbar />
      <Hero />
      <About />
      <WhatIDo />
      <Experience />
      <Skills />
      <Projects />
      <Contact />
      <Footer />
    </div>
  </div>
</template>

<script setup>
import { onMounted } from 'vue'
import Navbar from './components/Navbar.vue'
import Hero from './components/Hero.vue'
import About from './components/About.vue'
import WhatIDo from './components/WhatIDo.vue'
import Experience from './components/Experience.vue'
import Skills from './components/Skills.vue'
import Projects from './components/Projects.vue'
import Contact from './components/Contact.vue'
import Footer from './components/Footer.vue'

onMounted(() => {
  const script = document.createElement('script')

  script.src = 'https://homolog.edustore.online/widget/v1.js?v=20260814-cors'
  script.dataset.key = 'pk_live_5e86625044b9d4a48d04c4be43dfe41d07538262'
  script.async = true

  document.body.appendChild(script)
})
</script>

<style scoped>
.app {
  min-height: 100vh;
}
</style>

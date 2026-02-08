<template>
  <section id="servicos" class="section-padding">
    <div class="container-custom">
      <!-- Header -->
      <div class="max-w-3xl mx-auto text-center mb-16 space-y-4">
        <p class="text-primary-600 dark:text-primary-400 font-mono font-medium tracking-wide uppercase text-sm">
          Áreas de Atuação
        </p>
        <h2 class="heading-section text-gray-900 dark:text-white">
          O que eu
          <span class="text-gradient">faço</span>
        </h2>
        <p class="text-body">
          Especializado em desenvolvimento back-end, criando soluções robustas e escaláveis 
          para diversos tipos de aplicações.
        </p>
      </div>
      
      <!-- Cards de Serviços -->
      <div class="grid md:grid-cols-2 lg:grid-cols-3 gap-8">
        <div v-for="(service, index) in services" 
             :key="index"
             class="card group hover:border-primary-200 cursor-pointer"
             :style="{ animationDelay: `${index * 100}ms` }">
          <!-- Ícone -->
          <div class="w-14 h-14 bg-primary-100 rounded-xl flex items-center justify-center mb-6 group-hover:bg-primary-600 group-hover:scale-110 transition-all duration-300">
            <component :is="service.icon" class="w-7 h-7 text-primary-600 group-hover:text-white transition-colors" />
          </div>
          
          <!-- Conteúdo -->
          <h3 class="heading-card text-gray-900 dark:text-white mb-4">
            {{ service.title }}
          </h3>
          <p class="text-body text-sm">
            {{ service.description }}
          </p>
          
          <!-- Tags -->
          <div class="flex flex-wrap gap-2 mt-6">
            <span v-for="tech in service.techs" 
                  :key="tech"
                  class="text-xs px-3 py-1 bg-gray-100 dark:bg-gray-700 text-gray-700 dark:text-gray-300 rounded-full font-mono">
              {{ tech }}
            </span>
          </div>
        </div>
      </div>
    </div>
  </section>
</template>

<script setup>
import { h } from 'vue'

const services = [
  {
    title: 'APIs RESTful',
    description: 'Desenvolvimento de APIs robustas e escaláveis seguindo os princípios REST, com documentação completa e boas práticas de segurança.',
    techs: ['Spring Boot', 'Laravel', 'JWT'],
    icon: () => h('svg', { fill: 'none', stroke: 'currentColor', viewBox: '0 0 24 24' }, [
      h('path', { 'stroke-linecap': 'round', 'stroke-linejoin': 'round', 'stroke-width': '2', d: 'M8 9l3 3-3 3m5 0h3M5 20h14a2 2 0 002-2V6a2 2 0 00-2-2H5a2 2 0 00-2 2v12a2 2 0 002 2z' })
    ])
  },
  {
    title: 'Microserviços',
    description: 'Arquitetura de microserviços com comunicação assíncrona, mensageria e persistência poliglota para alta escalabilidade.',
    techs: ['RabbitMQ', 'PostgreSQL', 'MongoDB'],
    icon: () => h('svg', { fill: 'none', stroke: 'currentColor', viewBox: '0 0 24 24' }, [
      h('path', { 'stroke-linecap': 'round', 'stroke-linejoin': 'round', 'stroke-width': '2', d: 'M4 7v10c0 2.21 3.582 4 8 4s8-1.79 8-4V7M4 7c0 2.21 3.582 4 8 4s8-1.79 8-4M4 7c0-2.21 3.582-4 8-4s8 1.79 8 4m0 5c0 2.21-3.582 4-8 4s-8-1.79-8-4' })
    ])
  },
  {
    title: 'Sistemas Escaláveis',
    description: 'Desenvolvimento de aplicações preparadas para crescimento, com foco em performance, otimização e arquitetura robusta.',
    techs: ['SOLID', 'Design Patterns', 'Performance'],
    icon: () => h('svg', { fill: 'none', stroke: 'currentColor', viewBox: '0 0 24 24' }, [
      h('path', { 'stroke-linecap': 'round', 'stroke-linejoin': 'round', 'stroke-width': '2', d: 'M19 11H5m14 0a2 2 0 012 2v6a2 2 0 01-2 2H5a2 2 0 01-2-2v-6a2 2 0 012-2m14 0V9a2 2 0 00-2-2M5 11V9a2 2 0 012-2m0 0V5a2 2 0 012-2h6a2 2 0 012 2v2M7 7h10' })
    ])
  },
  {
    title: 'Otimização & Cache',
    description: 'Implementação de estratégias de cache e otimização de performance para melhorar a eficiência de aplicações.',
    techs: ['Redis', 'Cache Strategy', 'Performance'],
    icon: () => h('svg', { fill: 'none', stroke: 'currentColor', viewBox: '0 0 24 24' }, [
      h('path', { 'stroke-linecap': 'round', 'stroke-linejoin': 'round', 'stroke-width': '2', d: 'M13 10V3L4 14h7v7l9-11h-7z' })
    ])
  },
  {
    title: 'Deploy & Cloud',
    description: 'Experiência com deploy de aplicações em cloud (AWS EC2), containerização com Docker e práticas de DevOps.',
    techs: ['AWS', 'Docker', 'CI/CD'],
    icon: () => h('svg', { fill: 'none', stroke: 'currentColor', viewBox: '0 0 24 24' }, [
      h('path', { 'stroke-linecap': 'round', 'stroke-linejoin': 'round', 'stroke-width': '2', d: 'M3 15a4 4 0 004 4h9a5 5 0 10-.1-9.999 5.002 5.002 0 10-9.78 2.096A4.001 4.001 0 003 15z' })
    ])
  },
  {
    title: 'Integração de Sistemas',
    description: 'Integração com APIs externas, serviços de terceiros e desenvolvimento de ferramentas CLI para automação.',
    techs: ['API Integration', 'Python', 'Automação'],
    icon: () => h('svg', { fill: 'none', stroke: 'currentColor', viewBox: '0 0 24 24' }, [
      h('path', { 'stroke-linecap': 'round', 'stroke-linejoin': 'round', 'stroke-width': '2', d: 'M8 16H6a2 2 0 01-2-2V6a2 2 0 012-2h8a2 2 0 012 2v2m-6 12h8a2 2 0 002-2v-8a2 2 0 00-2-2h-8a2 2 0 00-2 2v8a2 2 0 002 2z' })
    ])
  }
]
</script>

<style scoped>
.card {
  animation: slideUp 0.6s ease-out forwards;
  opacity: 0;
}

@keyframes slideUp {
  to {
    opacity: 1;
    transform: translateY(0);
  }
  from {
    opacity: 0;
    transform: translateY(20px);
  }
}
</style>

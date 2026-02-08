<template>
  <section id="projetos" class="section-padding bg-gray-50 dark:bg-gray-800/50">
    <div class="container-custom">
      <!-- Header -->
      <div class="max-w-3xl mx-auto text-center mb-16 space-y-4">
        <p class="text-primary-600 dark:text-primary-400 font-mono font-medium tracking-wide uppercase text-sm">
          Portfólio GitHub
        </p>
        <h2 class="heading-section text-gray-900 dark:text-white">
          Projetos em
          <span class="text-gradient">Destaque</span>
        </h2>
        <p class="text-body">
          Alguns dos projetos que desenvolvi aplicando microserviços, padrões de projeto 
          e as melhores práticas de desenvolvimento.
        </p>
      </div>
      
      <!-- Grid de Projetos -->
      <div class="grid md:grid-cols-2 gap-8 max-w-5xl mx-auto">
        <div v-for="(project, index) in projects" 
             :key="index"
             class="card group hover:border-primary-300 relative overflow-hidden">
          <!-- Background decorativo no hover -->
          <div class="absolute inset-0 bg-gradient-to-br from-primary-600 to-accent-500 opacity-0 group-hover:opacity-5 transition-opacity"></div>
          
          <div class="relative">
            <!-- Header do Card -->
            <div class="flex items-start justify-between mb-4">
              <div class="w-12 h-12 bg-primary-100 rounded-xl flex items-center justify-center group-hover:bg-primary-600 transition-colors">
                <svg class="w-6 h-6 text-primary-600 group-hover:text-white transition-colors" fill="currentColor" viewBox="0 0 24 24">
                  <path d="M12 0c-6.626 0-12 5.373-12 12 0 5.302 3.438 9.8 8.207 11.387.599.111.793-.261.793-.577v-2.234c-3.338.726-4.033-1.416-4.033-1.416-.546-1.387-1.333-1.756-1.333-1.756-1.089-.745.083-.729.083-.729 1.205.084 1.839 1.237 1.839 1.237 1.07 1.834 2.807 1.304 3.492.997.107-.775.418-1.305.762-1.604-2.665-.305-5.467-1.334-5.467-5.931 0-1.311.469-2.381 1.236-3.221-.124-.303-.535-1.524.117-3.176 0 0 1.008-.322 3.301 1.23.957-.266 1.983-.399 3.003-.404 1.02.005 2.047.138 3.006.404 2.291-1.552 3.297-1.23 3.297-1.23.653 1.653.242 2.874.118 3.176.77.84 1.235 1.911 1.235 3.221 0 4.609-2.807 5.624-5.479 5.921.43.372.823 1.102.823 2.222v3.293c0 .319.192.694.801.576 4.765-1.589 8.199-6.086 8.199-11.386 0-6.627-5.373-12-12-12z"/>
                </svg>
              </div>
              
              <a :href="project.link" 
                 target="_blank" 
                 rel="noopener noreferrer"
                 class="text-primary-600 hover:text-primary-700 transition-colors">
                <svg class="w-5 h-5" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                  <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M10 6H6a2 2 0 00-2 2v10a2 2 0 002 2h10a2 2 0 002-2v-4M14 4h6m0 0v6m0-6L10 14"/>
                </svg>
              </a>
            </div>
            
            <!-- Título e Descrição -->
            <h3 class="heading-card text-gray-900 dark:text-white mb-3 text-gray-900 group-hover:text-primary-700 transition-colors">
              {{ project.title }}
            </h3>
            <p class="text-body text-sm mb-4">
              {{ project.description }}
            </p>
            
            <!-- Destaques -->
            <div class="mb-4">
              <p class="text-xs font-semibold text-gray-700 mb-2">Destaques:</p>
              <ul class="space-y-1">
                <li v-for="(highlight, i) in project.highlights" 
                    :key="i"
                    class="text-xs text-gray-600 flex items-start">
                  <svg class="w-4 h-4 text-accent-500 mr-2 flex-shrink-0 mt-0.5" fill="currentColor" viewBox="0 0 20 20">
                    <path fill-rule="evenodd" d="M10 18a8 8 0 100-16 8 8 0 000 16zm3.707-9.293a1 1 0 00-1.414-1.414L9 10.586 7.707 9.293a1 1 0 00-1.414 1.414l2 2a1 1 0 001.414 0l4-4z" clip-rule="evenodd"/>
                  </svg>
                  {{ highlight }}
                </li>
              </ul>
            </div>
            
            <!-- Tecnologias -->
            <div class="flex flex-wrap gap-2">
              <span v-for="tech in project.techs" 
                    :key="tech"
                    class="text-xs px-3 py-1 bg-gray-100 dark:bg-gray-700 text-gray-700 dark:text-gray-300 rounded-full font-mono">
                {{ tech }}
              </span>
            </div>
          </div>
        </div>
      </div>
      
      <!-- Link para GitHub -->
      <div class="text-center mt-12">
        <a href="https://github.com/lucasaita1" 
           target="_blank" 
           rel="noopener noreferrer"
           class="inline-flex items-center space-x-2 text-primary-600 hover:text-primary-700 font-semibold group">
          <span>Ver todos os projetos no GitHub</span>
          <svg class="w-5 h-5 group-hover:translate-x-1 transition-transform" fill="none" stroke="currentColor" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M17 8l4 4m0 0l-4 4m4-4H3"/>
          </svg>
        </a>
      </div>
    </div>
  </section>
</template>

<script setup>
const projects = [
  {
    title: 'Microserviços - Sistema de Usuários e E-mail',
    description: 'Arquitetura de microserviços com comunicação assíncrona para gerenciamento de usuários e notificações por e-mail.',
    highlights: [
      'Comunicação assíncrona via mensageria',
      'Persistência poliglota (SQL + NoSQL)',
      'Arquitetura orientada a eventos',
      'Baixo acoplamento e alta escalabilidade'
    ],
    techs: ['Java 17', 'Spring Boot', 'RabbitMQ', 'PostgreSQL', 'MongoDB', 'Docker'],
    link: 'https://github.com/lucasaita1/email-microservice-rabbitmq'
  },
  {
    title: 'Event API - Clean Architecture',
    description: 'API de eventos em Java com Spring Boot, focada em código robusto, escalável e testável. Deploy realizado no serviço EC2 da AWS.',
    highlights: [
      'Separação de responsabilidades',
      'Alta escalabilidade',
      'Modularidade e testabilidade',
      'Deploy em AWS EC2'
    ],
    techs: ['Java 17', 'Spring Boot', 'PostgreSQL', 'Flyway', 'AWS EC2'],
    link: 'https://github.com/lucasaita1/event-api-clean-architecture'
  },
  {
    title: 'Quick Shop E-commerce',
    description: 'Microsserviço escalável para gerenciamento de carrinhos de compras em e-commerce com integração a serviços externos.',
    highlights: [
      'APIs RESTful',
      'Regras de negócio complexas',
      'Cálculo de preços e descontos',
      'Persistência e cache de dados'
    ],
    techs: ['Java 17', 'Spring Boot', 'MongoDB', 'Redis'],
    link: 'https://github.com/lucasaita1/quick-shop-ecommerce'
  },
  {
    title: 'LucasFlix',
    description: 'API RESTful simulando plataforma de gerenciamento e streaming de filmes com autenticação JWT e segurança robusta.',
    highlights: [
      'Autenticação JWT',
      'Senhas criptografadas',
      'CRUD completo',
      'Documentação com Swagger'
    ],
    techs: ['Spring Security', 'JWT', 'Swagger', 'PostgreSQL'],
    link: 'https://github.com/lucasaita1/lucasflix'
  }
]
</script>

<style scoped>
</style>

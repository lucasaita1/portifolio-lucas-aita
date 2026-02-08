<template>
  <section id="experiencia" class="section-padding bg-gray-50 dark:bg-gray-800/50">
    <div class="container-custom">
      <!-- Header -->
      <div class="max-w-3xl mx-auto text-center mb-16 space-y-4">
        <p class="text-primary-600 dark:text-primary-400 font-mono font-medium tracking-wide uppercase text-sm">
          Trajetória Profissional
        </p>
        <h2 class="heading-section text-gray-900 dark:text-white">
          Experiência
          <span class="text-gradient">Profissional</span>
        </h2>
      </div>
      
      <!-- Timeline -->
      <div class="max-w-4xl mx-auto">
        <div class="relative">
          <!-- Linha vertical -->
          <div class="absolute left-0 md:left-1/2 transform md:-translate-x-1/2 h-full w-0.5 bg-gradient-to-b from-primary-200 via-primary-400 to-primary-200"></div>
          
          <!-- Items -->
          <div v-for="(exp, index) in experiences" 
               :key="index"
               class="relative mb-16 last:mb-0">
            <div class="md:flex md:items-center">
              <!-- Conteúdo (esquerda no desktop) -->
              <div :class="[
                'md:w-1/2',
                index % 2 === 0 ? 'md:pr-12 md:text-right' : 'md:pl-12 md:order-2'
              ]">
                <div class="card ml-8 md:ml-0 hover:border-primary-300 group cursor-pointer">
                  <!-- Período -->
                  <div class="flex items-center space-x-2 mb-3"
                       :class="index % 2 === 0 ? 'md:justify-end' : ''">
                    <svg class="w-4 h-4 text-primary-600" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                      <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M8 7V3m8 4V3m-9 8h10M5 21h14a2 2 0 002-2V7a2 2 0 00-2-2H5a2 2 0 00-2 2v12a2 2 0 002 2z"/>
                    </svg>
                    <span class="text-sm font-mono font-semibold text-primary-600">
                      {{ exp.period }}
                    </span>
                  </div>
                  
                  <!-- Empresa e Cargo -->
                  <h3 class="heading-card text-gray-900 dark:text-white mb-2 text-gray-900 dark:text-gray-100">
                    {{ exp.role }}
                  </h3>
                  <p class="text-accent-600 dark:text-accent-400 font-semibold mb-4">
                    {{ exp.company }}
                  </p>
                  
                  <!-- Descrição -->
                  <p class="text-body text-sm mb-4">
                    {{ exp.description }}
                  </p>
                  
                  <!-- Stacks -->
                  <div class="flex flex-wrap gap-2"
                       :class="index % 2 === 0 ? 'md:justify-end' : ''">
                    <span v-for="tech in exp.stack" 
                          :key="tech"
                          class="text-xs px-3 py-1 bg-primary-50 dark:bg-primary-900/30 text-primary-700 dark:text-primary-300 rounded-full font-mono">
                      {{ tech }}
                    </span>
                  </div>
                </div>
              </div>
              
              <!-- Marcador central -->
              <div class="absolute left-0 md:left-1/2 transform md:-translate-x-1/2 flex items-center justify-center">
                <div class="w-12 h-12 bg-white border-4 border-primary-600 rounded-full flex items-center justify-center shadow-lg group-hover:scale-110 transition-transform">
                  <div class="w-4 h-4 bg-primary-600 rounded-full"></div>
                </div>
              </div>
            </div>
          </div>
        </div>
      </div>
      
      <!-- Formação Acadêmica -->
      <div class="max-w-4xl mx-auto mt-20 pt-20 border-t border-gray-200 dark:border-gray-700">
        <h3 class="heading-card text-gray-900 dark:text-white text-center mb-12">
          Formação <span class="text-gradient">Acadêmica</span>
        </h3>
        
        <div class="grid md:grid-cols-2 gap-8">
          <div v-for="(edu, index) in education" 
               :key="index"
               class="card hover:border-primary-300 group">
            <div class="flex items-start space-x-4">
              <div class="w-12 h-12 bg-primary-100 rounded-xl flex items-center justify-center flex-shrink-0 group-hover:bg-primary-600 group-hover:scale-110 transition-all">
                <svg class="w-6 h-6 text-primary-600 group-hover:text-white transition-colors" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                  <path d="M12 14l9-5-9-5-9 5 9 5z"/>
                  <path d="M12 14l6.16-3.422a12.083 12.083 0 01.665 6.479A11.952 11.952 0 0012 20.055a11.952 11.952 0 00-6.824-2.998 12.078 12.078 0 01.665-6.479L12 14z"/>
                  <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M12 14l9-5-9-5-9 5 9 5zm0 0l6.16-3.422a12.083 12.083 0 01.665 6.479A11.952 11.952 0 0012 20.055a11.952 11.952 0 00-6.824-2.998 12.078 12.078 0 01.665-6.479L12 14zm-4 6v-7.5l4-2.222"/>
                </svg>
              </div>
              
              <div class="flex-1">
                <h4 class="font-semibold text-gray-900 dark:text-white mb-1">{{ edu.degree }}</h4>
                <p class="text-sm text-primary-600 dark:text-primary-400 font-medium mb-2">{{ edu.institution }}</p>
                <p class="text-xs text-gray-600 dark:text-gray-400 font-mono">{{ edu.period }}</p>
                <span v-if="edu.status" class="inline-block mt-2 text-xs px-3 py-1 bg-green-100 dark:bg-green-900/30 text-green-700 dark:text-green-300 rounded-full font-semibold">
                  {{ edu.status }}
                </span>
              </div>
            </div>
          </div>
        </div>
      </div>
    </div>
  </section>
</template>

<script setup>
const experiences = [
  {
    period: 'jan/2026 - atual',
    role: 'Desenvolvedor de Software Júnior',
    company: 'EduStore',
    description: 'Promovido a desenvolvedor júnior após destacada performance como estagiário. Continuando o desenvolvimento e otimização de sistemas complexos, com foco em arquitetura de software e boas práticas de desenvolvimento.',
    stack: ['PHP', 'Laravel', 'Vue.js', 'Redis', 'MySQL']
  },
  {
    period: 'out/2025 - dez/2025',
    role: 'Desenvolvedor de Software | Estágio',
    company: 'EduStore',
    description: 'Refatoração do sistema de gerenciamento de cache da API, desenvolvendo soluções para unificar e padronizar a criação de chaves. Implementação de ferramenta CLI para consulta e monitoramento de chaves de cache ativas.',
    stack: ['PHP', 'Laravel', 'Vue.js', 'Redis', 'Cache']
  },
  {
    period: 'ago/2023 - out/2025',
    role: 'Consultor de Vendas',
    company: 'Academia Fitness Hall',
    description: 'Desenvolvi habilidades de comunicação, prospecção e retenção de clientes, e capacidade analítica na execução de estratégias de vendas.',
    stack: ['Comunicação', 'Vendas', 'Atendimento']
  }
]

const education = [
  {
    degree: 'Pós-Graduação: Engenharia de Software, DevOps e Transformação Digital',
    institution: 'PUCPR',
    period: 'Setembro/2025 - Em andamento',
    status: 'Cursando'
  },
  {
    degree: 'Graduação: Análise e Desenvolvimento de Sistemas',
    institution: 'Uniasselvi',
    period: '2024',
    status: 'Concluído'
  }
]
</script>

<style scoped>
</style>

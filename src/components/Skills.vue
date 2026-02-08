<template>
  <section id="habilidades" class="section-padding">
    <div class="container-custom">
      <!-- Header -->
      <div class="max-w-3xl mx-auto text-center mb-16 space-y-4">
        <p class="text-primary-600 dark:text-primary-400 font-mono font-medium tracking-wide uppercase text-sm">
          Stack Tecnológico
        </p>
        <h2 class="heading-section text-gray-900 dark:text-white">
          Habilidades
          <span class="text-gradient">Técnicas</span>
        </h2>
      </div>
      
      <!-- Categorias de Skills -->
      <div class="space-y-12">
        <!-- Linguagens -->
        <div>
          <h3 class="heading-card text-gray-900 dark:text-white mb-6 text-center md:text-left">
            <span class="text-primary-600">01.</span> Linguagens de Programação
          </h3>
          <div class="flex flex-wrap gap-3 justify-center md:justify-start">
            <span v-for="skill in languages" 
                  :key="skill"
                  class="skill-tag hover:bg-primary-600 hover:text-white cursor-pointer transition-all hover:scale-105">
              {{ skill }}
            </span>
          </div>
        </div>
        
        <!-- Frameworks -->
        <div>
          <h3 class="heading-card text-gray-900 dark:text-white mb-6 text-center md:text-left">
            <span class="text-primary-600">02.</span> Frameworks & Bibliotecas
          </h3>
          <div class="flex flex-wrap gap-3 justify-center md:justify-start">
            <span v-for="skill in frameworks" 
                  :key="skill"
                  class="skill-tag hover:bg-primary-600 hover:text-white cursor-pointer transition-all hover:scale-105">
              {{ skill }}
            </span>
          </div>
        </div>
        
        <!-- Bancos de Dados -->
        <div>
          <h3 class="heading-card text-gray-900 dark:text-white mb-6 text-center md:text-left">
            <span class="text-primary-600">03.</span> Bancos de Dados
          </h3>
          <div class="flex flex-wrap gap-3 justify-center md:justify-start">
            <span v-for="skill in databases" 
                  :key="skill"
                  class="skill-tag hover:bg-primary-600 hover:text-white cursor-pointer transition-all hover:scale-105">
              {{ skill }}
            </span>
          </div>
        </div>
        
        <!-- Cloud & DevOps -->
        <div>
          <h3 class="heading-card text-gray-900 dark:text-white mb-6 text-center md:text-left">
            <span class="text-primary-600">04.</span> Cloud & DevOps
          </h3>
          <div class="flex flex-wrap gap-3 justify-center md:justify-start">
            <span v-for="skill in devops" 
                  :key="skill"
                  class="skill-tag hover:bg-primary-600 hover:text-white cursor-pointer transition-all hover:scale-105">
              {{ skill }}
            </span>
          </div>
        </div>
        
        <!-- Ferramentas & Outros -->
        <div>
          <h3 class="heading-card text-gray-900 dark:text-white mb-6 text-center md:text-left">
            <span class="text-primary-600">05.</span> Ferramentas & Outros
          </h3>
          <div class="flex flex-wrap gap-3 justify-center md:justify-start">
            <span v-for="skill in tools" 
                  :key="skill"
                  class="skill-tag hover:bg-primary-600 hover:text-white cursor-pointer transition-all hover:scale-105">
              {{ skill }}
            </span>
          </div>
        </div>
      </div>
      
      <!-- Competências Principais -->
      <div class="mt-16 pt-16 border-t border-gray-200 dark:border-gray-700">
        <h3 class="heading-card text-gray-900 dark:text-white mb-12 text-center">
          Competências <span class="text-gradient">Principais</span>
        </h3>
        
        <div class="grid md:grid-cols-2 lg:grid-cols-3 gap-6">
          <div v-for="(competency, index) in competencies" 
               :key="index"
               class="relative overflow-hidden rounded-xl bg-gradient-to-br from-primary-50 to-accent-50 dark:from-primary-900/20 dark:to-accent-900/20 p-6 hover:shadow-lg transition-all group cursor-pointer">
            <!-- Background decorativo -->
            <div class="absolute inset-0 bg-gradient-to-br from-primary-600 to-accent-500 opacity-0 group-hover:opacity-10 transition-opacity"></div>
            
            <div class="relative">
              <div class="flex items-center justify-between mb-4">
                <h4 class="font-semibold text-gray-900 dark:text-gray-100">{{ competency.name }}</h4>
                <span class="text-2xl font-display font-bold text-primary-600 dark:text-primary-400">{{ competency.level }}</span>
              </div>
              
              <!-- Barra de progresso -->
              <div class="h-2 bg-gray-200 dark:bg-gray-700 rounded-full overflow-hidden">
                <div class="h-full bg-gradient-to-r from-primary-600 to-accent-500 rounded-full transition-all duration-1000 group-hover:scale-x-105"
                     :style="{ width: competency.level }"></div>
              </div>
            </div>
          </div>
        </div>
      </div>
    </div>
  </section>
</template>

<script setup>
const languages = [
  'Java (Core, POO, Collections, Streams)',
  'PHP',
  'Python',
  'JavaScript',
  'HTML5',
  'CSS3',
  'SQL'
]

const frameworks = [
  'Spring Boot',
  'Spring Security',
  'Spring Data JPA',
  'Spring AMQP',
  'Laravel',
  'Vue.js',
  'Tailwind CSS'
]

const databases = [
  'PostgreSQL',
  'MySQL',
  'MongoDB',
  'Redis'
]

const devops = [
  'AWS (EC2)',
  'Docker',
  'GitHub Actions',
  'CI/CD',
  'Linux'
]

const tools = [
  'Git',
  'GitHub',
  'RabbitMQ',
  'Flyway',
  'Lombok',
  'Swagger',
  'JWT',
  'Password Encoder'
]

const competencies = [
  { name: 'Java & Spring Boot', level: '90%' },
  { name: 'PHP & Laravel', level: '85%' },
  { name: 'Arquitetura de Software', level: '85%' },
  { name: 'APIs RESTful', level: '90%' },
  { name: 'Bancos de Dados SQL', level: '85%' },
  { name: 'Bancos NoSQL', level: '80%' },
  { name: 'Docker & Containers', level: '75%' },
  { name: 'Git & Versionamento', level: '90%' },
  { name: 'Cloud Computing (AWS)', level: '70%' }
]
</script>

<style scoped>
</style>

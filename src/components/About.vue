<template>
  <section id="sobre" class="section-padding bg-gray-50 dark:bg-gray-800/50 transition-colors">
    <div class="container-custom">
      <div class="grid lg:grid-cols-2 gap-16 items-center">
        <!-- Imagem/Visual -->
        <div class="relative order-2 lg:order-1">
          <div class="relative w-full aspect-square max-w-lg mx-auto">
            <!-- Background decorativo -->
            <div class="absolute inset-0 bg-gradient-to-br from-primary-200 to-accent-200 dark:from-primary-800 dark:to-accent-800 rounded-3xl transform rotate-6 transition-colors"></div>
            <div class="absolute inset-0 bg-gradient-to-tl from-primary-600 to-accent-500 dark:from-primary-500 dark:to-accent-400 rounded-3xl transform -rotate-3 opacity-10 dark:opacity-20 transition-colors"></div>
            
            <!-- Foto -->
            <div class="relative rounded-3xl overflow-hidden h-full shadow-2xl">
              <img src="/lucas-aita.jpg" 
                   alt="Lucas Aita" 
                   class="w-full h-full object-cover"
                   loading="lazy" />
            </div>
          </div>
        </div>
        
        <!-- Conteúdo -->
        <div class="space-y-8 order-1 lg:order-2">
          <div class="space-y-4">
            <p class="text-primary-600 dark:text-primary-400 font-mono font-medium tracking-wide uppercase text-sm">
              Sobre Mim
            </p>
            <h2 class="heading-section text-gray-900 dark:text-white">
              Sou Lucas Aita,
              <span class="text-gradient block">desenvolvedor back-end</span>
            </h2>
          </div>
          
          <div class="space-y-4 text-body">
            <p>
              Desenvolvedor apaixonado por criar <span class="font-semibold text-gray-900 dark:text-white">soluções robustas e escaláveis</span>. Com experiência 
              em <span class="font-semibold text-gray-900 dark:text-white">PHP/Laravel</span> e <span class="font-semibold text-gray-900 dark:text-white">Java/Spring Boot</span>, atualmente 
              trabalho na <span class="font-semibold text-gray-900 dark:text-white">EduStore</span>, onde desenvolvo e otimizo sistemas complexos.
            </p>
            <p>
              Meu foco está em entregar <span class="font-semibold text-gray-900 dark:text-white">código limpo e intuitivo</span>, seguindo 
              princípios como <span class="font-semibold text-gray-900 dark:text-white">SOLID</span> e padrões de projeto. 
              Experiência prática em <span class="font-semibold text-gray-900 dark:text-white">microserviços</span>, mensageria, cache e deploy em cloud (AWS).
            </p>
            <p>
              Além do desenvolvimento, estou cursando <span class="font-semibold text-gray-900 dark:text-white">Pós-Graduação em Engenharia de Software, DevOps e Transformação Digital</span> pela PUCPR, 
              sempre buscando me aprimorar e estar atualizado com as melhores práticas do mercado.
            </p>
          </div>
          
          <!-- Informações -->
          <div class="grid sm:grid-cols-2 gap-6 pt-4">
            <div class="space-y-3">
              <div class="flex items-start space-x-3">
                <svg class="w-5 h-5 text-primary-600 dark:text-primary-400 mt-1 flex-shrink-0" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                  <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M3 8l7.89 5.26a2 2 0 002.22 0L21 8M5 19h14a2 2 0 002-2V7a2 2 0 00-2-2H5a2 2 0 00-2 2v10a2 2 0 002 2z"/>
                </svg>
                <div>
                  <p class="text-sm font-semibold text-gray-900 dark:text-white">Email</p>
                  <a href="mailto:lucasaita4000@gmail.com" class="text-sm text-gray-600 dark:text-gray-400 hover:text-primary-600 dark:hover:text-primary-400 transition-colors">
                    lucasaita4000@gmail.com
                  </a>
                </div>
              </div>
              
              <div class="flex items-start space-x-3">
                <svg class="w-5 h-5 text-primary-600 dark:text-primary-400 mt-1 flex-shrink-0" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                  <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M17.657 16.657L13.414 20.9a1.998 1.998 0 01-2.827 0l-4.244-4.243a8 8 0 1111.314 0z"/>
                  <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M15 11a3 3 0 11-6 0 3 3 0 016 0z"/>
                </svg>
                <div>
                  <p class="text-sm font-semibold text-gray-900 dark:text-white">Localização</p>
                  <p class="text-sm text-gray-600 dark:text-gray-400">Porto Alegre/Curitiba</p>
                </div>
              </div>
            </div>
            
            <div class="space-y-3">
              <div class="flex items-start space-x-3">
                <svg class="w-5 h-5 text-primary-600 dark:text-primary-400 mt-1 flex-shrink-0" fill="currentColor" viewBox="0 0 24 24">
                  <path d="M12 0c-6.626 0-12 5.373-12 12 0 5.302 3.438 9.8 8.207 11.387.599.111.793-.261.793-.577v-2.234c-3.338.726-4.033-1.416-4.033-1.416-.546-1.387-1.333-1.756-1.333-1.756-1.089-.745.083-.729.083-.729 1.205.084 1.839 1.237 1.839 1.237 1.07 1.834 2.807 1.304 3.492.997.107-.775.418-1.305.762-1.604-2.665-.305-5.467-1.334-5.467-5.931 0-1.311.469-2.381 1.236-3.221-.124-.303-.535-1.524.117-3.176 0 0 1.008-.322 3.301 1.23.957-.266 1.983-.399 3.003-.404 1.02.005 2.047.138 3.006.404 2.291-1.552 3.297-1.23 3.297-1.23.653 1.653.242 2.874.118 3.176.77.84 1.235 1.911 1.235 3.221 0 4.609-2.807 5.624-5.479 5.921.43.372.823 1.102.823 2.222v3.293c0 .319.192.694.801.576 4.765-1.589 8.199-6.086 8.199-11.386 0-6.627-5.373-12-12-12z"/>
                </svg>
                <div>
                  <p class="text-sm font-semibold text-gray-900 dark:text-white">GitHub</p>
                  <a href="https://github.com/lucasaita1" target="_blank" rel="noopener noreferrer" class="text-sm text-gray-600 dark:text-gray-400 hover:text-primary-600 dark:hover:text-primary-400 transition-colors">
                    github.com/lucasaita1
                  </a>
                </div>
              </div>
              
              <div class="flex items-start space-x-3">
                <svg class="w-5 h-5 text-primary-600 dark:text-primary-400 mt-1 flex-shrink-0" fill="currentColor" viewBox="0 0 24 24">
                  <path d="M20.447 20.452h-3.554v-5.569c0-1.328-.027-3.037-1.852-3.037-1.853 0-2.136 1.445-2.136 2.939v5.667H9.351V9h3.414v1.561h.046c.477-.9 1.637-1.85 3.37-1.85 3.601 0 4.267 2.37 4.267 5.455v6.286zM5.337 7.433c-1.144 0-2.063-.926-2.063-2.065 0-1.138.92-2.063 2.063-2.063 1.14 0 2.064.925 2.064 2.063 0 1.139-.925 2.065-2.064 2.065zm1.782 13.019H3.555V9h3.564v11.452zM22.225 0H1.771C.792 0 0 .774 0 1.729v20.542C0 23.227.792 24 1.771 24h20.451C23.2 24 24 23.227 24 22.271V1.729C24 .774 23.2 0 22.222 0h.003z"/>
                </svg>
                <div>
                  <p class="text-sm font-semibold text-gray-900 dark:text-white">LinkedIn</p>
                  <a href="https://www.linkedin.com/in/lucas-aita/" target="_blank" rel="noopener noreferrer" class="text-sm text-gray-600 dark:text-gray-400 hover:text-primary-600 dark:hover:text-primary-400 transition-colors">
                    lucas-aita
                  </a>
                </div>
              </div>
              
              <div class="flex items-start space-x-3">
                <svg class="w-5 h-5 text-primary-600 dark:text-primary-400 mt-1 flex-shrink-0" fill="currentColor" viewBox="0 0 24 24">
                  <path d="M12 2.163c3.204 0 3.584.012 4.85.07 3.252.148 4.771 1.691 4.919 4.919.058 1.265.069 1.645.069 4.849 0 3.205-.012 3.584-.069 4.849-.149 3.225-1.664 4.771-4.919 4.919-1.266.058-1.644.07-4.85.07-3.204 0-3.584-.012-4.849-.07-3.26-.149-4.771-1.699-4.919-4.92-.058-1.265-.07-1.644-.07-4.849 0-3.204.013-3.583.07-4.849.149-3.227 1.664-4.771 4.919-4.919 1.266-.057 1.645-.069 4.849-.069zm0-2.163c-3.259 0-3.667.014-4.947.072-4.358.2-6.78 2.618-6.98 6.98-.059 1.281-.073 1.689-.073 4.948 0 3.259.014 3.668.072 4.948.2 4.358 2.618 6.78 6.98 6.98 1.281.058 1.689.072 4.948.072 3.259 0 3.668-.014 4.948-.072 4.354-.2 6.782-2.618 6.979-6.98.059-1.28.073-1.689.073-4.948 0-3.259-.014-3.667-.072-4.947-.196-4.354-2.617-6.78-6.979-6.98-1.281-.059-1.69-.073-4.949-.073zm0 5.838c-3.403 0-6.162 2.759-6.162 6.162s2.759 6.163 6.162 6.163 6.162-2.759 6.162-6.163c0-3.403-2.759-6.162-6.162-6.162zm0 10.162c-2.209 0-4-1.79-4-4 0-2.209 1.791-4 4-4s4 1.791 4 4c0 2.21-1.791 4-4 4zm6.406-11.845c-.796 0-1.441.645-1.441 1.44s.645 1.44 1.441 1.44c.795 0 1.439-.645 1.439-1.44s-.644-1.44-1.439-1.44z"/>
                </svg>
                <div>
                  <p class="text-sm font-semibold text-gray-900 dark:text-white">Instagram</p>
                  <a href="https://www.instagram.com/lucasp.aita/" target="_blank" rel="noopener noreferrer" class="text-sm text-gray-600 dark:text-gray-400 hover:text-primary-600 dark:hover:text-primary-400 transition-colors">
                    @lucasp.aita
                  </a>
                </div>
              </div>
            </div>
          </div>
        </div>
      </div>
    </div>
  </section>
</template>

<script setup>
</script>

<style scoped>
</style>

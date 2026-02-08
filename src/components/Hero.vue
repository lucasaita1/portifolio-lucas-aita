<template>
  <section id="inicio" class="min-h-screen flex items-center section-padding pt-32 bg-white dark:bg-gray-900 transition-colors">
    <div class="container-custom">
      <div class="grid lg:grid-cols-2 gap-16 items-center">
        <!-- Conteúdo -->
        <div class="space-y-8 animate-fade-in">
          <div class="space-y-4">
            <p class="text-primary-600 dark:text-primary-400 font-mono font-medium tracking-wide uppercase text-sm">
              Desenvolvedor Back-End
            </p>
            <h1 class="heading-display text-gray-900 dark:text-white">
              Construindo sistemas
              <span class="text-gradient block">robustos e escaláveis</span>
            </h1>
            <p class="text-body max-w-xl">
              Especializado em <span class="font-semibold text-gray-900 dark:text-white">Java</span>, 
              <span class="font-semibold text-gray-900 dark:text-white">Spring Boot</span>, 
              <span class="font-semibold text-gray-900 dark:text-white">PHP</span> e 
              <span class="font-semibold text-gray-900 dark:text-white">Laravel</span>. 
              Desenvolvendo soluções de alta qualidade com foco em escalabilidade e boas práticas.
            </p>
          </div>
          
          <!-- CTAs -->
          <div class="flex flex-wrap gap-4">
            <a href="#projetos" class="btn-primary">
              Ver Projetos
              <svg class="w-5 h-5 ml-2" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M17 8l4 4m0 0l-4 4m4-4H3"/>
              </svg>
            </a>
            <a href="#contato" class="btn-secondary">
              Entre em Contato
            </a>
          </div>
          
          <!-- Stats -->
          <div class="grid grid-cols-3 gap-8 pt-8 border-t border-gray-200 dark:border-gray-700">
            <div class="space-y-1">
              <p class="font-display font-bold text-3xl text-primary-600 dark:text-primary-400">1+</p>
              <p class="text-sm text-gray-600 dark:text-gray-400">Anos de Experiência</p>
            </div>
            <div class="space-y-1">
              <p class="font-display font-bold text-3xl text-primary-600 dark:text-primary-400">4+</p>
              <p class="text-sm text-gray-600 dark:text-gray-400">Projetos no GitHub</p>
            </div>
            <div class="space-y-1">
              <p class="font-display font-bold text-3xl text-primary-600 dark:text-primary-400">10+</p>
              <p class="text-sm text-gray-600 dark:text-gray-400">Tecnologias</p>
            </div>
          </div>
        </div>
        
        <!-- Imagem/Visual -->
        <div class="relative lg:block hidden">
          <div class="relative w-full h-[600px] flex items-center justify-center">
            <!-- Círculos decorativos animados -->
            <div class="absolute inset-0 flex items-center justify-center">
              <div class="absolute w-96 h-96 bg-primary-100 rounded-full blur-3xl opacity-30 animate-float"></div>
              <div class="absolute w-72 h-72 bg-accent-100 rounded-full blur-3xl opacity-30 animate-float" style="animation-delay: 1s;"></div>
            </div>
            
            <!-- Código decorativo -->
            <div class="relative bg-gradient-to-br from-primary-900 to-primary-700 dark:from-primary-800 dark:to-primary-950 rounded-2xl p-8 shadow-2xl w-full max-w-lg transition-colors">
              <div class="flex items-center space-x-2 mb-4">
                <div class="w-3 h-3 rounded-full bg-red-400 dark:bg-red-500"></div>
                <div class="w-3 h-3 rounded-full bg-yellow-400 dark:bg-yellow-500"></div>
                <div class="w-3 h-3 rounded-full bg-green-400 dark:bg-green-500"></div>
              </div>
              <pre class="text-xs md:text-sm font-mono text-primary-50 dark:text-gray-100 leading-relaxed"><code><span class="text-accent-300 dark:text-accent-400">@SpringBootApplication</span>
<span class="text-green-300">public class</span> <span class="text-yellow-300">Application</span> {
    
    <span class="text-green-300">public static void</span> <span class="text-blue-300">main</span>(String[] args) {
        SpringApplication.<span class="text-blue-300">run</span>(
            Application.<span class="text-yellow-300">class</span>, 
            args
        );
    }
    
    <span class="text-accent-300">@Bean</span>
    <span class="text-green-300">public</span> Service <span class="text-blue-300">service</span>() {
        <span class="text-green-300">return new</span> <span class="text-yellow-300">ServiceImpl</span>();
    }
}</code></pre>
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

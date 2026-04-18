<script setup>
import { ref } from 'vue';
import { Menu, X } from 'lucide-vue-next';

const isMenuOpen = ref(false);

const scrollToSection = (id) => {
  const element = document.getElementById(id);
  if (element) {
    element.scrollIntoView({ behavior: 'smooth' });
    isMenuOpen.value = false;
  }
};
</script>

<template>
  <header class="fixed top-0 left-0 right-0 z-50 py-4 px-4 sm:px-6 lg:px-8 transition-all duration-300">
    
    <div class="max-w-7xl mx-auto bg-white/90 backdrop-blur-md border border-pink-100/50 shadow-lg rounded-[2rem] px-6">
      
      <div class="flex justify-between items-center h-16"> <div class="flex items-center cursor-pointer group" @click="scrollToSection('home')">
          <div class="relative">
            <img src="/logo.png" alt="Dee Bakes Logo" class="h-12 w-auto object-contain transition-transform group-hover:rotate-12" />
          </div>
        </div>
        
        <nav class="hidden md:flex gap-2 font-medium text-gray-700 uppercase tracking-widest text-xs">
          <button 
            v-for="item in ['home', 'products', 'about', 'contact']" 
            :key="item"
            @click="scrollToSection(item)" 
            class="px-4 py-2 rounded-full hover:bg-bakery-pink hover:text-bakery-accent transition-all duration-300 capitalize font-bold"
          >
            {{ item }}
          </button>
        </nav>

        <button 
          @click="isMenuOpen = !isMenuOpen"
          class="md:hidden p-2 rounded-full hover:bg-bakery-pink transition-colors text-gray-700"
        >
          <X v-if="isMenuOpen" :size="20" />
          <Menu v-else :size="20" />
        </button>
      </div>
    </div>

    <transition name="fade">
      <div v-if="isMenuOpen" class="md:hidden mt-2 bg-white rounded-[2rem] shadow-xl p-6 border border-pink-100">
        <div class="flex flex-col gap-4 text-center">
          <button v-for="item in ['home', 'products', 'about', 'contact']" :key="item" 
            @click="scrollToSection(item)" class="py-2 text-gray-700 font-bold uppercase tracking-widest text-sm border-b border-pink-50 last:border-0">
            {{ item }}
          </button>
        </div>
      </div>
    </transition>
  </header>
</template>

<style scoped>
.fade-enter-active, .fade-leave-active {
  transition: opacity 0.3s ease, transform 0.3s ease;
}
.fade-enter-from, .fade-leave-to {
  opacity: 0;
  transform: translateY(-10px);
}
</style>
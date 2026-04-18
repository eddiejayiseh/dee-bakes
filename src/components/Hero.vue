<script setup>
import { ChevronDown } from 'lucide-vue-next';

defineProps({
  imageUrl: {
    type: String,
    required: true
  }
});

const scrollToProducts = () => {
  const element = document.getElementById('products');
  if (element) {
    element.scrollIntoView({ behavior: 'smooth' });
  }
};
</script>

<template>
  <section id="home" class="relative h-screen flex items-center justify-center overflow-hidden">
    <div class="absolute inset-0">
      <img 
        :src="imageUrl" 
        alt="Fresh baked goods"
        class="w-full h-full object-cover"
      />
      <div class="absolute inset-0 bg-black/50"></div> 
    </div>

    <div class="relative z-10 text-center text-white px-4 max-w-3xl mx-auto pt-16 flex flex-col items-center">
      

      <h1 class="text-5xl sm:text-6xl md:text-7xl mb-2 font-serif font-bold tracking-tight">
        Dee Bakes
      </h1>
      
      <h2 class="text-2xl sm:text-3xl md:text-4xl mb-6 text-bakery-pink font-light tracking-wide">
        Freshly Baked with Love
      </h2>

      <p class="text-lg sm:text-xl md:text-2xl mb-10 text-gray-200 max-w-2xl leading-relaxed">
        Homemade cookies, banana bread & cinnamon rolls baked with quality ingredients.
      </p>

      <button 
        @click="scrollToProducts"
        class="bg-bakery-accent hover:bg-pink-700 text-white font-bold px-10 py-4 rounded-full transition-all duration-300 transform hover:scale-110 shadow-2xl active:scale-95"
      >
        View Our Menu
      </button>
    </div>

    <button 
      @click="scrollToProducts"
      class="absolute bottom-8 left-1/2 transform -translate-x-1/2 text-white animate-bounce opacity-70 hover:opacity-100 transition-opacity"
    >
      <ChevronDown :size="48" />
    </button>
  </section>
</template>
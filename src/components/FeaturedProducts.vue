<script setup>
import ImageWithFallback from './ImageWithFallback.vue';
defineProps({
  products: {
    type: Array,
    required: true
  }
})
</script>

<template>
  <section class="py-16 px-6 bg-white">
    <div class="max-w-6xl mx-auto">
      
      <h2 class="text-4xl font-serif font-bold text-center text-bakery-accent mb-12">
        Our Best Sellers
      </h2>

      <div class="grid grid-cols-1 md:grid-cols-3 gap-8">
        
        <div v-for="product in products" :key="product.name" class="bg-bakery-pink rounded-2xl overflow-hidden shadow-lg hover:shadow-xl transition-shadow duration-300">
         <ImageWithFallback 
  :src="product.imageUrl" 
  :alt="product.name" 
  class="w-full h-64 object-cover" 
/>
          <div class="p-6 text-center">
            <h3 class="text-2xl font-serif font-bold mb-3">{{ product.name }}</h3>
            <p class="text-gray-600 leading-relaxed">{{ product.description }}</p>
            <button class="mt-6 text-bakery-accent font-bold hover:underline">
              Order Now →
            </button>
          </div>
        </div>

      </div>

    </div>
  </section>
</template>
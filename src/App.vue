<script setup>
import Header from './components/Header.vue';
import Hero from './components/Hero.vue';
import FeaturedProducts from './components/FeaturedProducts.vue';
import ProductsMenu from './components/ProductsMenu.vue';
import About from './components/About.vue';
import Contact from './components/Contact.vue';
import Footer from './components/Footer.vue';
import AIChatAssistant from './components/AIChatAssistant.vue';


const featuredProducts = [
  {
    name: 'Signature Cookies',
    description: 'Freshly baked chocolate chip, triple chocolate, and double chocolate cookies...',
    imageUrl: '/cookie.jpeg' 
  },
  {
    name: 'Banana Bread',
    description: 'Moist and flavorful banana bread made with ripe bananas...',
    imageUrl: '/banana-bread.jpg' 
  },
  {
    name: 'Cinnamon Rolls',
    description: 'Soft, fluffy cinnamon rolls generously topped with cream cheese frosting.',
    imageUrl: 'https://images.unsplash.com/photo-1657314100759-9549d7772298?crop=entropy&cs=tinysrgb&fit=max&fm=jpg&ixid=M3w3Nzg4Nzd8MHwxfHNlYXJjaHwxfHxjaW5uYW1vbiUyMHJvbGxzJTIwZnJvc3Rpbmd8ZW58MXx8fHwxNzcxOTI0MzA2fDA&ixlib=rb-4.1.0&q=80&w=1080'
  }
];

const heroImage = "https://images.unsplash.com/photo-1547458784-e71db357bfb4?crop=entropy&cs=tinysrgb&fit=max&fm=jpg&ixid=M3w3Nzg4Nzd8MHwxfHNlYXJjaHwxfHxob21lJTIwYmFrZXJ5JTIwa2l0Y2hlbnxlbnwxfHx8fDE3NzE5Njc4Njd8MA&ixlib=rb-4.1.0&q=80&w=1080";
</script>

<template>
  <div class="min-h-screen bg-bakery-pink text-gray-900 font-sans">
    
    <Header /> 
    
    <main>
      <Hero :imageUrl="heroImage" /> 
      <FeaturedProducts :products="featuredProducts" />
      <ProductsMenu /> 
      <About />
      <Contact />
    </main>

    <Footer />
    <AIChatAssistant />
    
  </div>
</template>
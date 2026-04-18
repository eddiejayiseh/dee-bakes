<script setup>
import { Heart, Award, Clock } from 'lucide-vue-next';
</script>

<template>
  <section id="about" class="py-16 px-4 bg-bakery-pink">
    <div class="max-w-6xl mx-auto">
      <h2 class="text-4xl text-center mb-12 font-serif font-bold text-bakery-accent">
        Our Story
      </h2>

      <div class="grid grid-cols-1 md:grid-cols-2 gap-12 items-center mb-16">
        <div>
          <p class="text-gray-800 mb-4 leading-relaxed text-lg">
            Welcome to Dee Bakes, a small home-based bakery run by a final year masters student. What started as a hobby for baking in my home kitchen has grown into a sweet treat hub, patronised by many.
          </p>
          <p class="text-gray-800 mb-4 leading-relaxed text-lg">
            Every morning, I rise early to prepare cookies, banana bread, and cinnamon rolls from scratch using hand-sourced recipes and premium ingredients. I believe that the best baked goods come from the heart, and I pour my love into every creation.
          </p>
          <p class="text-gray-800 leading-relaxed text-lg font-medium">
            Whether you're celebrating a special occasion or simply treating yourself to something sweet, I'm here to make your day a little brighter with homemade goodness.
          </p>
        </div>

        <div class="space-y-8">
          
          <div class="flex gap-4 items-start">
            <div class="bg-white p-3 rounded-full flex-shrink-0 shadow-sm">
              <Heart class="w-6 h-6 text-bakery-accent" />
            </div>
            <div>
              <h3 class="text-xl font-bold mb-1 text-gray-900 font-serif">Made with Love</h3>
              <p class="text-gray-700">Every recipe is crafted with care and the finest ingredients.</p>
            </div>
          </div>

          <div class="flex gap-4 items-start">
            <div class="bg-white p-3 rounded-full flex-shrink-0 shadow-sm">
              <Award class="w-6 h-6 text-bakery-accent" />
            </div>
            <div>
              <h3 class="text-xl font-bold mb-1 text-gray-900 font-serif">Quality Guaranteed</h3>
              <p class="text-gray-700">I never compromise on quality or freshness.</p>
            </div>
          </div>

          <div class="flex gap-4 items-start">
            <div class="bg-white p-3 rounded-full flex-shrink-0 shadow-sm">
              <Clock class="w-6 h-6 text-bakery-accent" />
            </div>
            <div>
              <h3 class="text-xl font-bold mb-1 text-gray-900 font-serif">Fresh Daily</h3>
              <p class="text-gray-700">Baked fresh every morning, never from frozen.</p>
            </div>
          </div>

        </div>
      </div>
    </div>
  </section>
</template>
<script setup>
import { Cookie, Croissant, Coffee, CakeSlice } from 'lucide-vue-next';

const menuCategories = [
  {
    icon: Cookie,
    category: 'Cookies',
    items: [
      { name: 'Chocolate Chip', price: 'HUF 1800 for 6' },
      { name: 'Double Chocolate', price: 'HUF 1800 for 6' },  
      { name: 'Oreos with m&ms', price: 'HUF 2000 for 6' },
      { name: 'Triple Chocolate', price: 'HUF 3000 for 6' },
    ]
  },
  {
    icon: CakeSlice,
    category: 'Banana Bread',
    items: [
      { name: 'Classic Loaf', price: 'HUF 3000' },
      { name: 'Chocolate Chip', price: 'HUF 3000' },
      { name: 'Snickers', price: 'HUF 3500' },
      { name: 'Extra filling', price: 'HUF 500' }
    ]
  },
  {
    icon: Croissant,
    category: 'Cinnamon Rolls',
    items: [
      { name: 'Regular Size', price: 'HUF 500 each' },
      { name: 'Mini Rolls (4)', price: 'HUF 2000' },
      { name: '6-Pack', price: 'HUF 3000' },
      { name: 'Dozen', price: 'HUF 5000' }
    ]
  },
  {
    icon: Coffee,
    category: 'Custom Orders',
    items: [
      { name: 'Banana Bread', price: 'Custom' },
      { name: 'Event Cookies', price: 'Custom' },
      { name: 'Gift Boxes', price: 'Custom' },
      { name: 'Bulk Orders', price: 'Custom' }
    ]
  }
];
</script>

<template>
  <section id="products" class="py-16 px-4 bg-white">
    <div class="max-w-7xl mx-auto px-4 pb-16">
      <h2 class="text-4xl text-center mb-4 font-serif font-bold text-bakery-accent">
        Our Menu
      </h2>
      <p class="text-center text-gray-600 mb-12 max-w-2xl mx-auto">
        All items are made fresh to order. Custom orders require 3-5 days notice. 
      </p>

      <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-8">
        
        <div 
          v-for="(category, index) in menuCategories" 
          :key="index"
          class="bg-bakery-pink/30 border border-pink-100 rounded-2xl p-6 shadow-sm hover:shadow-lg transition-all duration-300 hover:scale-105"
        >
          <div class="flex items-center gap-3 mb-6 border-b border-pink-200 pb-4">
            <component :is="category.icon" class="w-8 h-8 text-bakery-accent" />
            <h3 class="text-xl font-bold font-serif text-gray-800">{{ category.category }}</h3>
          </div>
          
          <ul class="space-y-3">
            <li v-for="(item, itemIndex) in category.items" :key="itemIndex" class="flex justify-between items-start text-sm">
              <span class="text-gray-700 font-medium">{{ item.name }}</span>
              <span class="text-bakery-accent font-bold ml-2">{{ item.price }}</span>
            </li>
          </ul>
        </div>

      </div>
    </div>
  </section>
</template>
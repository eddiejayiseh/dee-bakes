<script setup>
import { ref } from 'vue';
import { Mail, Phone, MapPin, Instagram, Facebook } from 'lucide-vue-next';

const formData = ref({ name: '', email: '', message: '' });

const handleSubmit = () => {
  alert("Thank you for your message! We'll get back to you soon.");
  formData.value = { name: '', email: '', message: '' };
};
</script>

<template>
  <section id="contact" class="py-16 px-4 bg-bakery-accent text-white">
    <div class="max-w-6xl mx-auto">
      <h2 class="text-4xl text-center mb-12 font-serif font-bold">Get in Touch</h2>

      <div class="grid grid-cols-1 md:grid-cols-2 gap-12">
        <div>
          <h3 class="text-2xl mb-6 font-serif font-bold">Contact Information</h3>
          
          <div class="space-y-4 mb-8 text-lg">
            <div class="flex items-center gap-4">
              <Phone class="w-6 h-6 text-pink-300" />
              <span>(555) 123-4567</span>
            </div>
            <div class="flex items-center gap-4">
              <Mail class="w-6 h-6 text-pink-300" />
              <span>hello@deebakes.com</span>
            </div>
            <div class="flex items-center gap-4">
              <MapPin class="w-6 h-6 text-pink-300" />
              <span>Home-based bakery • Local pickup available</span>
            </div>
          </div>

          <div class="bg-white/10 p-6 rounded-2xl border border-white/20">
            <h4 class="text-xl mb-3 font-bold">Order Hours</h4>
            <div class="space-y-2 text-pink-100">
              <p>• Orders accepted Sunday - Wednesday</p>
              <p>• Pickup times by appointment</p>
              <p>• Custom orders: 3-5 days notice required</p>
            </div>
          </div>

          <div class="flex gap-4 mt-8">
            <a href="#" class="bg-bakery-pink hover:bg-white text-bakery-accent p-4 rounded-full transition-all hover:scale-110 shadow-lg">
              <Instagram class="w-6 h-6" />
            </a>
            <a href="#" class="bg-bakery-pink hover:bg-white text-bakery-accent p-4 rounded-full transition-all hover:scale-110 shadow-lg">
              <Facebook class="w-6 h-6" />
            </a>
          </div>
        </div>

        <div class="bg-white/5 p-8 rounded-3xl border border-white/10 shadow-2xl">
          <h3 class="text-2xl mb-6 font-serif font-bold">Send Us a Message</h3>
          <form @submit.prevent="handleSubmit" class="space-y-5">
            <div>
              <label for="name" class="block mb-2 text-sm font-medium">Name</label>
              <input type="text" id="name" v-model="formData.name" required class="w-full px-4 py-3 rounded-xl bg-white/10 border border-white/20 focus:outline-none focus:border-pink-300 focus:ring-2 focus:ring-pink-300 text-white placeholder-white/50 transition-all" />
            </div>
            <div>
              <label for="email" class="block mb-2 text-sm font-medium">Email</label>
              <input type="email" id="email" v-model="formData.email" required class="w-full px-4 py-3 rounded-xl bg-white/10 border border-white/20 focus:outline-none focus:border-pink-300 focus:ring-2 focus:ring-pink-300 text-white placeholder-white/50 transition-all" />
            </div>
            <div>
              <label for="message" class="block mb-2 text-sm font-medium">Message</label>
              <textarea id="message" v-model="formData.message" required rows="4" class="w-full px-4 py-3 rounded-xl bg-white/10 border border-white/20 focus:outline-none focus:border-pink-300 focus:ring-2 focus:ring-pink-300 text-white placeholder-white/50 transition-all"></textarea>
            </div>
            <button type="submit" class="w-full bg-bakery-pink hover:bg-white text-bakery-accent px-6 py-4 rounded-xl transition-all font-bold text-lg shadow-lg hover:shadow-xl transform hover:-translate-y-1">
              Send Message
            </button>
          </form>
        </div>
      </div>
    </div>
  </section>
</template>
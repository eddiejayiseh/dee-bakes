<script setup>
import { ref, onMounted, nextTick } from 'vue';
import OpenAI from 'openai';
import { X, Send } from 'lucide-vue-next'; 

// --- STATE MANAGEMENT ---
const isChatOpen = ref(false); 
const inputValue = ref('');
const isTyping = ref(false);
const messagesContainer = ref(null);
const assistantName = "Dee's Assistant";

const messages = ref([
  { id: 1, sender: 'assistant', text: 'Hi there! I’m Dee’s Assistant. What can I help you with today?', timestamp: Date.now() }
]);

const openai = new OpenAI({
  apiKey: import.meta.env.VITE_OPENAI_API_KEY,
  dangerouslyAllowBrowser: true 
});

const systemInstruction = {
  role: 'system',
  content: `You are a friendly, helpful customer service assistant for "Dee Bakes", a small home bakery.
   Keep your answers concise, warm, and professional.
   Our cookie flavors are: Chocolate Chip, Double Chocolate, Oreos with m&ms, Triple Chocolate.
   Our banana bread flavors are: Classic Loaf, Chocolate Chip, Snickers, A different option can be requested.
   Prices:
   Cookies: chocolate chip & double chocolate are HUF 1800 for 6, Oreos with m&ms are HUF 2000 for 6, Triple Chocolate is HUF 3000 for 6.
   Banana Bread: HUF 3000 for a classic loaf, HUF 3000 for chocolate chip, HUF 3500 for snickers, and extra filling is HUF 500. A different option can be requested and price is based on the descretion of the owner.
   Cinnamon Rolls are HUF 500 each. 
   Allergens: All products contain gluten and dairy. Ingredients can be modified upon request. 
   Kindly state your allergies and we can adjust the recipe accordingly. 
   Revert every non-bakery query to a bakery-related topic. If you don't know the answer, say "I'm not sure, but I can find out for you!"`
};

// Helper function to format time
const formatTime = (timestamp) => {
  if (!timestamp) return '';
  const date = new Date(timestamp);
  return date.toLocaleTimeString([], { hour: '2-digit', minute: '2-digit' });
};

// Scroll to bottom helper
const scrollToBottom = async () => {
  await nextTick();
  if (messagesContainer.value) {
    messagesContainer.value.scrollTop = messagesContainer.value.scrollHeight;
  }
};

// --- CHAT LOGIC ---
const handleSendMessage = async () => {
  if (!inputValue.value.trim()) return;

  const userText = inputValue.value;
  messages.value.push({ id: Date.now(), sender: 'user', text: userText, timestamp: Date.now() });
  
  inputValue.value = '';
  isTyping.value = true;
  await scrollToBottom();

  try {
    const apiMessages = [
      systemInstruction,
      ...messages.value.map(msg => ({ role: msg.sender === 'user' ? 'user' : 'assistant', content: msg.text }))
    ];

    const response = await openai.chat.completions.create({
      model: 'gpt-4o-mini', 
      messages: apiMessages,
      temperature: 0.7, 
    });

    messages.value.push({ 
      id: Date.now(),
      sender: 'assistant', 
      text: response.choices[0].message.content,
      timestamp: Date.now()
    });

  } catch (error) {
    console.error("OpenAI API Error:", error);
    messages.value.push({ 
      id: Date.now(),
      sender: 'assistant', 
      text: 'Oops! The oven timer went off and I got distracted. Could you try asking that again?',
      timestamp: Date.now()
    });
  } finally {
    isTyping.value = false;
    await scrollToBottom();
  }
};
</script>

<template>
  <div class="fixed bottom-6 right-6 z-50">
    <button 
      @click="isChatOpen = !isChatOpen"
      class="w-16 h-16 rounded-full shadow-2xl transition-all duration-300 transform flex items-center justify-center border-4 border-white"
      :class="[isChatOpen ? 'bg-gray-700 rotate-90 scale-90' : 'bg-bakery-accent hover:bg-bakery-pink scale-100']"
    >
      <span v-if="!isChatOpen" class="text-3xl">🍪</span>
      <span v-else class="text-2xl text-white">✕</span>
    </button>

    <div v-if="isChatOpen" class="absolute bottom-20 right-0 w-[90vw] sm:w-[380px] h-[550px] flex flex-col bg-white rounded-3xl shadow-2xl border border-pink-100 overflow-hidden">
      
      <div class="flex items-center justify-between p-4 bg-bakery-accent text-white">
        <div class="flex items-center gap-3">
          <div class="bg-white p-1 rounded-full text-2xl">👩‍🍳</div>
          <div>
            <h3 class="font-bold font-serif text-lg">{{ assistantName }}</h3>
            <p class="text-[10px] text-pink-100 uppercase tracking-widest">Powered by Open AI</p>
          </div>
        </div>
        <button @click="isChatOpen = false" class="p-2 hover:bg-white/20 rounded-full">
          <X class="w-6 h-6" />
        </button>
      </div>

      <div ref="messagesContainer" class="flex-1 overflow-y-auto p-4 space-y-4 bg-bakery-pink/20">
        <div v-for="message in messages" :key="message.id" class="flex flex-col" :class="message.sender === 'user' ? 'items-end' : 'items-start'">
          <div class="max-w-[85%] rounded-2xl p-3 shadow-sm" :class="message.sender === 'user' ? 'bg-bakery-accent text-white rounded-tr-sm' : 'bg-white text-gray-800 rounded-tl-sm'">
            <p class="text-sm whitespace-pre-wrap">{{ message.text }}</p>
          </div>
          <span class="text-[10px] mt-1 text-gray-400">
            {{ formatTime(message.timestamp) }}
          </span>
        </div>
        
        <div v-if="isTyping" class="flex justify-start">
          <div class="bg-white rounded-2xl p-3 shadow-sm text-gray-400 text-xs animate-pulse">
            Thinking...
          </div>
        </div>
      </div>

      <div class="p-4 bg-white border-t border-pink-100">
        <div class="flex gap-2">
          <input
            v-model="inputValue"
            @keydown.enter="handleSendMessage"
            placeholder="Ask about cookies..."
            class="flex-1 px-4 py-2 bg-gray-50 border border-gray-200 rounded-full focus:outline-none focus:border-bakery-accent text-sm"
          />
          <button @click="handleSendMessage" class="bg-bakery-accent text-white rounded-full p-2 w-10 h-10 flex items-center justify-center hover:bg-opacity-90 transition-colors">
            <Send class="w-4 h-4" />
          </button>
        </div>
      </div>
    </div>
  </div>
</template>
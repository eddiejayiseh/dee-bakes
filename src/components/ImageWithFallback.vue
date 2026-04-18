<script setup>
import { ref } from 'vue'

defineProps({
  src: { type: String, required: true },
  alt: { type: String, default: 'Bakery Image' }
})

const didError = ref(false)
const handleError = () => { didError.value = true }

const ERROR_IMG = 'data:image/svg+xml;base64,PHN2ZyB3aWR0aD0iNDAiIGhlaWdodD0iNDAiIHhtbG5zPSJodHRwOi8vd3d3LnczLm9yZy8yMDAwL3N2ZyI+PHJlY3Qgd2lkdGg9IjEwMCUiIGhlaWdodD0iMTAwJSIgZmlsbD0iI2VZWmVZWiIvPjwvc3ZnPg=='
</script>

<template>
  <div v-if="didError" class="bg-gray-100 flex items-center justify-center w-full h-full min-h-[200px]">
    <img :src="ERROR_IMG" alt="Error loading image" class="opacity-20" />
  </div>

  <img 
    v-else 
    :src="src" 
    :alt="alt" 
    @error="handleError" 
  />
</template>
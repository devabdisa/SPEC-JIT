<script setup>
import { ref } from "vue";

const name = ref("");
</script>

<template>
  <div class="container">
    <h1>Enter your name</h1>
    <input v-model="name" type="text" placeholder="What's your name?" />

    <!-- Conditional Rendering: Only show if name is not empty -->
    <div v-if="name.trim() !== ''" class="greeting">Hello, {{ name }}!</div>
  </div>
</template>

<style scoped>
.container {
  display: flex;
  flex-direction: column;
  gap: 10px;
  align-items: center;
}

h1 {
  font-size: 1.5rem;
  margin-bottom: 10px;
}
</style>

<template>
  <header class="header">
    <h1>Cooking Masterclass</h1>
    <p>❤️ Wishlist ({{ wishlistCount }})</p>
  </header>
</template>

<script setup>
defineProps({
  wishlistCount: Number
})
</script>

<style scoped>
.header {
  background: #ff6b35;
  color: white;
  padding: 1rem 2rem;

  display: flex;
  justify-content: space-between;
  align-items: center;
}
</style>
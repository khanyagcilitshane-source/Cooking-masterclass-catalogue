<template>
  <div>
    <Header
      :wishlistCount="wishlist.length"
    />

    <main class="container">

      <CourseCard
        v-for="course in courses"
        :key="course.id"
        :course="course"
        @save="addToWishlist(course)"
      />

    </main>
  </div>
</template>

<script setup>
import { ref } from 'vue'

import Header from './components/Header.vue'
import CourseCard from './components/CourseCard.vue'

const wishlist = ref([])

const courses = ref([
  {
    id: 1,
    title: 'Italian Pasta Mastery',
    chef: 'Chef Marco',
    level: 'Beginner',
    price: 499,
    available: true
  },

  {
    id: 2,
    title: 'French Pastry Basics',
    chef: 'Chef Claire',
    level: 'Intermediate',
    price: 699,
    available: false
  },

  {
    id: 3,
    title: 'Sushi Essentials',
    chef: 'Chef Kenji',
    level: 'Advanced',
    price: 799,
    available: true
  },

  {
    id: 4,
    title: 'Cake Decoration',
    chef: 'Chef Sarah',
    level: 'Beginner',
    price: 399,
    available: true
  }
])

function addToWishlist(course) {
  wishlist.value.push(course)
}
</script>

<style>
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

body {
  background: #f4f4f4;
  font-family: Arial, sans-serif;
}

.container {
  padding: 2rem;

  display: grid;

  grid-template-columns:
    repeat(auto-fit, minmax(250px, 1fr));

  gap: 20px;
}
</style>

<template>
  <div class="card">
    <h2>{{ course.title }}</h2>

    <p>
      <strong>Chef:</strong>
      {{ course.chef }}
    </p>

    <p>
      <strong>Level:</strong>
      {{ course.level }}
    </p>

    <p class="price">
      R{{ course.price }}
    </p>

    <p
      v-if="course.available"
      class="available"
    >
      Available
    </p>

    <p
      v-else
      class="sold-out"
    >
      Sold Out
    </p>

    <button
      @click="saveCourse"
      :disabled="!course.available"
    >
      Save Course
    </button>
  </div>
</template>

<script setup>
const props = defineProps({
  course: Object
})

const emit = defineEmits(['save'])

function saveCourse() {
  emit('save')
}
</script>

<style scoped>
.card {
  background: white;
  padding: 20px;
  border-radius: 10px;
  box-shadow: 0 2px 8px rgba(0,0,0,.1);
}

.price {
  font-size: 1.2rem;
  font-weight: bold;
}

.available {
  color: green;
}

.sold-out {
  color: red;
}

button {
  width: 100%;
  padding: 10px;
  border: none;
  background: #ff6b35;
  color: white;
  border-radius: 5px;
  cursor: pointer;
}

button:disabled {
  background: grey;
  cursor: not-allowed;
}
</style>
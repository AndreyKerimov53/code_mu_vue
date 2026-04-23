<template>
  <div class="home-container">
    <button class="tasks-button" @click="goToTasks">
      Перейти к заданиям
    </button>
  </div>
</template>

<script setup>
import { useRouter } from 'vue-router';

const router = useRouter();

const goToTasks = () => {
  router.push('/Tasks');
};
</script>

<style scoped>
.home-container {
  min-height: 70vh;
  display: flex;
  align-items: center;
  justify-content: center;
}

.tasks-button {
  background: #2b9cff;
  border: none;
  color: white;
  padding: 16px 40px;
  border-radius: 50px;
  font-size: 1.2rem;
  font-weight: 600;
  cursor: pointer;
  transition: all 0.3s ease;
}

.tasks-button:hover {
  background: #3ea5ff;
  transform: translateY(-3px);
  box-shadow: 0 10px 25px rgba(43, 156, 255, 0.4);
}
</style>
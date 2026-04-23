<script setup>
</script>

<template>
  <div class="app">
    <header>
      <img alt="Vue logo" class="logo" src="./assets/logo.svg" width="125" height="125" />
      <nav>
        <router-link to="/">Главная</router-link>
        <router-link to="/Tasks">Задания</router-link>
      </nav>
    </header>

    <main>
      <router-view />
    </main>
  </div>
</template>

<style>
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

body {
  background: #0a0a0a;
  min-height: 100vh;
  font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif;
  position: relative;
  overflow-x: hidden;
}

/* Бумажные самолетики на фоне */
body::before {
  content: '';
  position: fixed;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  background-image: url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 24 24' fill='none' stroke='%234a4a4a' stroke-width='1.2' stroke-linecap='round' stroke-linejoin='round'%3E%3Cpath d='M22 2L11 13M22 2l-7 20-4-9-9-4 20-7z'/%3E%3C/svg%3E");
  background-repeat: repeat;
  background-size: 45px;
  background-position: 0 0;
  pointer-events: none;
  z-index: 0;
  opacity: 0.1;
}

body::after {
  content: '';
  position: fixed;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  background-image: url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 24 24' fill='none' stroke='%234a4a4a' stroke-width='1' stroke-linecap='round' stroke-linejoin='round'%3E%3Cpath d='M22 2L11 13M22 2l-7 20-4-9-9-4 20-7z'/%3E%3C/svg%3E");
  background-repeat: repeat;
  background-size: 28px;
  background-position: 60px 60px;
  pointer-events: none;
  z-index: 0;
  opacity: 0.07;
}

.app {
  max-width: 1400px;
  margin: 0 auto;
  padding: 40px 20px;
  position: relative;
  z-index: 1;
}

header {
  background: #1f1f1f;
  border-radius: 20px;
  padding: 20px 30px;
  margin-bottom: 40px;
  display: flex;
  align-items: center;
  justify-content: space-between;
  flex-wrap: wrap;
  gap: 20px;
  border: 1px solid #2c2c2c;
}

.logo {
  display: block;
}

nav {
  display: flex;
  gap: 20px;
}

nav a {
  text-decoration: none;
  color: #d9d9d9;
  padding: 8px 20px;
  border-radius: 30px;
  background: #2c2c2c;
  font-size: 14px;
  transition: all 0.2s;
}

nav a:hover {
  background: #2b9cff;
  color: white;
}

nav a.router-link-active {
  background: #2b9cff;
  color: white;
}

@media (max-width: 768px) {
  .app {
    padding: 20px 15px;
  }
  
  header {
    flex-direction: column;
    text-align: center;
  }
}

::-webkit-scrollbar {
  width: 6px;
}

::-webkit-scrollbar-track {
  background: #1a1a1a;
}

::-webkit-scrollbar-thumb {
  background: #2b9cff;
  border-radius: 10px;
}
</style>
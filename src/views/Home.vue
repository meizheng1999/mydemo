<script setup lang="ts">
import { useRouter } from 'vue-router'

const router = useRouter()

const handleLogout = () => {
  localStorage.removeItem('token')
  router.push('/login')
}
</script>

<template>
  <div class="home-container">
    <header class="header">
      <h1>首页</h1>
      <button class="logout-button" @click="handleLogout">登出</button>
    </header>
    <main class="main-content">
      <div class="welcome-message">
        <h2>欢迎访问首页！</h2>
        <p>您已成功登录系统。</p>
      </div>
      <div class="features">
        <div class="feature-card">
          <h3>功能一</h3>
          <p>这是系统的第一个功能</p>
        </div>
        <div class="feature-card">
          <h3>功能二</h3>
          <p>这是系统的第二个功能</p>
        </div>
        <div class="feature-card">
          <h3>功能三</h3>
          <p>这是系统的第三个功能</p>
        </div>
      </div>
    </main>
  </div>
</template>

<style scoped>
.home-container {
  min-height: 100vh;
  display: flex;
  flex-direction: column;
}

.header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 20px;
  background-color: #f5f5f5;
  border-bottom: 1px solid #ddd;
}

h1 {
  margin: 0;
  color: #333;
}

.logout-button {
  padding: 8px 16px;
  background-color: #f44336;
  color: white;
  border: none;
  border-radius: 4px;
  cursor: pointer;
}

.logout-button:hover {
  background-color: #d32f2f;
}

.main-content {
  flex: 1;
  padding: 40px;
}

.welcome-message {
  text-align: center;
  margin-bottom: 40px;
}

.welcome-message h2 {
  font-size: 24px;
  color: #333;
}

.features {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
  gap: 20px;
}

.feature-card {
  padding: 20px;
  border: 1px solid #ddd;
  border-radius: 8px;
  box-shadow: 0 2px 4px rgba(0, 0, 0, 0.1);
}

.feature-card h3 {
  margin-top: 0;
  color: #4CAF50;
}
</style>
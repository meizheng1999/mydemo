<script setup lang="ts">
import { ref } from 'vue'
import { useRouter } from 'vue-router'
import { ElMessage } from 'element-plus'

const router = useRouter()
const username = ref('')
const password = ref('')
const loading = ref(false)

const handleLogin = () => {
  if (!username.value || !password.value) {
    ElMessage.warning('请输入用户名和密码')
    return
  }

  loading.value = true

  setTimeout(() => {
    localStorage.setItem('token', 'mock-token')
    loading.value = false
    ElMessage.success('登录成功')
    router.push('/')
  }, 1000)
}
</script>

<template>
  <div class="login-page">
    <div class="login-left">
      <div class="logo-wrapper">
        <div class="logo">
          <svg viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg">
            <path d="M12 2L2 7L12 12L22 7L12 2Z" stroke="white" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"/>
            <path d="M2 17L12 22L22 17" stroke="white" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"/>
            <path d="M2 12L12 17L22 12" stroke="white" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"/>
          </svg>
        </div>
      </div>
      <h1 class="brand-title">企业管理系统</h1>
      <p class="brand-slogan">专业、高效、智能的企业数字化解决方案</p>
    </div>
    <div class="login-form-container">
      <div class="form-wrapper">
        <div class="form-header">
          <h2>欢迎登录</h2>
          <p class="form-subtitle">请输入您的账户信息以继续</p>
        </div>
        <el-form @submit.prevent="handleLogin" label-width="0" class="login-form">
          <el-form-item prop="username" class="form-item">
            <el-input
              v-model="username"
              placeholder="用户名"
              size="large"
              clearable
              class="input-item"
              autocomplete="off"
            >
              <template #prefix>
                <svg class="input-icon" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg">
                  <path d="M20 21V19C20 17.9391 19.5786 16.9217 18.8284 16.1716C18.0783 15.4214 17.0609 15 16 15H8C6.93913 15 5.92172 15.4214 5.17157 16.1716C4.42143 16.9217 4 17.9391 4 19V21" stroke="#909399" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"/>
                  <path d="M12 11C14.2091 11 16 9.20914 16 7C16 4.79086 14.2091 3 12 3C9.79086 3 8 4.79086 8 7C8 9.20914 9.79086 11 12 11Z" stroke="#909399" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"/>
                </svg>
              </template>
            </el-input>
          </el-form-item>
          <el-form-item prop="password" class="form-item">
            <el-input
              v-model="password"
              type="password"
              placeholder="密码"
              size="large"
              show-password
              @keyup.enter="handleLogin"
              class="input-item"
              autocomplete="off"
            >
              <template #prefix>
                <svg class="input-icon" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg">
                  <path d="M12 15C13.6569 15 15 13.6569 15 12C15 10.3431 13.6569 9 12 9C10.3431 9 9 10.3431 9 12C9 13.6569 10.3431 15 12 15Z" stroke="#909399" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"/>
                  <path d="M19.9171 11.6364C20.7546 10.4423 21.25 9.05228 21.25 7.56364C21.25 4.50171 18.7613 2 15.5 2H8.5C5.23865 2 2.75 4.50171 2.75 7.56364C2.75 9.05228 3.24537 10.4423 4.08286 11.6364" stroke="#909399" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"/>
                  <path d="M2.75 22H21.25" stroke="#909399" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"/>
                  <path d="M2.75 15H21.25" stroke="#909399" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"/>
                </svg>
              </template>
            </el-input>
          </el-form-item>
          <el-form-item class="form-item">
            <el-button
              type="primary"
              size="large"
              class="login-btn"
              :loading="loading"
              native-type="submit"
            >
              登录
            </el-button>
          </el-form-item>
        </el-form>
        <div class="form-footer">
          <p class="footer-text">© 2024 企业管理系统. All rights reserved.</p>
        </div>
      </div>
    </div>
  </div>
</template>

<style scoped>
.login-page {
  width: 100%;
  height: 100vh;
  display: flex;
  background: linear-gradient(135deg, #f5f7fa 0%, #c3cfe2 100%);
  overflow: hidden;
}

.login-left {
  width: 100%;
  height: 100%;
  padding: 0 100px;
  background: linear-gradient(135deg, #1e3c72 0%, #2a5298 100%);
  color: white;
  display: flex;
  flex-direction: column;
  justify-content: center;
}

.logo-wrapper {
  margin-bottom: 40px;
}

.logo {
  width: 80px;
  height: 80px;
  background: rgba(255, 255, 255, 0.1);
  border-radius: 16px;
  display: flex;
  align-items: center;
  justify-content: center;
  backdrop-filter: blur(10px);
  box-shadow: 0 8px 32px rgba(0, 0, 0, 0.2);
}

.logo svg {
  width: 48px;
  height: 48px;
}

.brand-title {
  font-size: 48px;
  font-weight: 700;
  margin: 0 0 20px;
  line-height: 1.2;
  letter-spacing: -0.5px;
}

.brand-slogan {
  font-size: 18px;
  margin: 0;
  opacity: 0.85;
  line-height: 1.6;
}

.login-form-container {
  width: 50%;
  height: 100%;
  padding:  0 100px;
  display: flex;
  align-items: center;
  justify-content: center;
}

.form-wrapper {
  width: 100%;
  max-width: 480px;
}

.form-header {
  margin-bottom: 50px;
}

.form-header h2 {
  margin: 0 0 12px;
  font-size: 32px;
  font-weight: 600;
  color: #303133;
  letter-spacing: -0.3px;
}

.form-subtitle {
  margin: 0;
  font-size: 15px;
  color: #909399;
  line-height: 1.5;
}

.form-item {
  margin-bottom: 28px;
}

.input-item :deep(.el-input__wrapper) {
  padding: 14px 16px;
  border-radius: 10px;
  box-shadow: 0 2px 8px rgba(0, 0, 0, 0.06);
  transition: all 0.3s ease;
}

.input-item :deep(.el-input__wrapper.is-focus) {
  box-shadow: 0 4px 16px rgba(30, 60, 114, 0.12);
}

.input-icon {
  width: 20px;
  height: 20px;
  color: #c0c4cc;
  transition: color 0.3s ease;
}

.input-item :deep(.el-input__wrapper.is-focus) .input-icon {
  color: #409eff;
}

.login-btn {
  width: 100%;
  padding: 16px;
  background: linear-gradient(135deg, #1e3c72 0%, #2a5298 100%);
  border: none;
  border-radius: 10px;
  font-size: 16px;
  font-weight: 500;
  box-shadow: 0 4px 16px rgba(30, 60, 114, 0.25);
  transition: all 0.3s ease;
}

.login-btn:hover {
  transform: translateY(-2px);
  box-shadow: 0 6px 24px rgba(30, 60, 114, 0.35);
}

.login-btn:active {
  transform: translateY(0);
}

.login-btn :deep(.el-loading-spinner) {
  circle {
    stroke: #ffffff;
  }
}

.form-footer {
  margin-top: 40px;
  text-align: center;
}

.footer-text {
  margin: 0;
  font-size: 14px;
  color: #c0c4cc;
  line-height: 1.5;
}
</style>

<template>
  <div class="login-page">
    <div class="login-card">
      <h1>Авторизация</h1>
      <form @submit.prevent="handleLogin" class="login-form">
        <div class="form-group">
          <label for="email">Логин:</label>
          <input
            v-model="form.login"
            type="email"
            id="email"
            required
            :class="{ error: errors.login }"
          />
          <span v-if="errors.login" class="error-message">{{ errors.login }}</span>
        </div>
        
        <div class="form-group">
          <label for="password">Пароль:</label>
          <input
            v-model="form.password"
            type="password"
            id="password"
            required
            :class="{ error: errors.password }"
          />
          <span v-if="errors.password" class="error-message">{{ errors.password }}</span>
        </div>
        
        <button type="submit" :disabled="isLoading">
          {{ isLoading ? 'Вход...' : 'Войти' }}
        </button>
      </form>
    </div>
  </div>
</template>

<script setup lang="ts">
import { ref } from 'vue'

interface FormData {
  login: string
  password: string
}

interface Errors {
  login?: string
  password?: string
}

const form = ref<FormData>({
  login: '',
  password: ''
})

const errors = ref<Errors>({})
const isLoading = ref(false)

const handleLogin = async () => {
  // Пока заглушка — очистим ошибки и покажем loading
  errors.value = {}
  isLoading.value = true
  
  // Симуляция API-запроса (2 сек)
  await new Promise(resolve => setTimeout(resolve, 2000))
  
  isLoading.value = false
  console.log('Login attempt:', form.value)
  
  // TODO: реальный запрос к Spring Boot
}
</script>

<style lang="scss" scoped>
.login-page {
  min-height: 100vh;
  display: flex;
  align-items: center;
  justify-content: center;
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  padding: 20px;
}

.login-card {
  background: white;
  padding: 2rem;
  border-radius: 12px;
  box-shadow: 0 20px 40px rgba(0,0,0,0.1);
  width: 100%;
  max-width: 400px;
}

.login-form {
  display: flex;
  flex-direction: column;
  gap: 1rem;
}

.form-group {
  display: flex;
  flex-direction: column;
  gap: 0.5rem;
}

label {
  font-weight: 500;
  color: #333;
}

input {
  padding: 12px;
  border: 2px solid #e1e5e9;
  border-radius: 8px;
  font-size: 16px;
  transition: border-color 0.3s;

  &:focus {
    outline: none;
    border-color: #667eea;
  }

  &.error {
    border-color: #e74c3c;
  }
}

.error-message {
  color: #e74c3c;
  font-size: 0.875rem;
}

button {
  padding: 14px;
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  color: white;
  border: none;
  border-radius: 8px;
  font-size: 16px;
  font-weight: 500;
  cursor: pointer;
  transition: opacity 0.3s;

  &:hover:not(:disabled) {
    opacity: 0.9;
  }

  &:disabled {
    opacity: 0.7;
    cursor: not-allowed;
  }
}
</style>

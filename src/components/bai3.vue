<template>
  <div class="p-4 border mb-3">
    <h3>Bài 3: Thông tin cá nhân</h3>

    <div class="mb-2">
      <label>Họ và Tên:</label>
      <input v-model="userInfo.name" />
    </div>

    <div class="mb-2">
      <label>Tuổi:</label>
      <input type="number" v-model="userInfo.age" />
    </div>

    <div class="mb-2">
      <label>Email:</label>
      <input type="email" v-model="userInfo.email" />
    </div>

    <hr />

    <p><b>Họ tên:</b> {{ userInfo.name }}</p>
    <p><b>Tuổi:</b> {{ userInfo.age }}</p>
    <p><b>Email:</b> {{ userInfo.email }}</p>
  </div>
</template>

<script setup>
import { reactive } from 'vue'

const userInfo = reactive({
  name: '',
  age: null,
  email: ''
})
</script>

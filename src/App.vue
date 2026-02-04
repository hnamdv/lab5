<template>
  <div class="container p-4">
    <h1>LAB 5 – VueJS</h1>

    <hr />
    <Bai1 />

    <hr />
    <Bai2 />

    <hr />
    <Bai3 />

    <hr />
    <h2>Bài 4: Blog App</h2>
    <CreatePost @add-post="addPost" />
    <PostList :posts="posts" />
  </div>
</template>

<script setup>
import { ref } from 'vue'

// Bài 1 - 2 - 3
import Bai1 from './components/bai1.vue'
import Bai2 from './components/bai2.vue'
import Bai3 from './components/bai3.vue'

// Bài 4
import CreatePost from './components/CreatePost.vue'
import PostList from './components/PostList.vue'

const posts = ref([
  {
    title: 'Bật Mí 8 Nguyên Tắc Phối Màu Quần Áo Sành Điệu',
    author: 'Nguyễn Văn Tèo',
    content: 'Bạn có thể phối áo màu xanh lá, quần màu kem...'
  }
])

const addPost = (post) => {
  posts.value.unshift(post)
}
</script>

<style>
.container {
  padding: 20px;
}
</style>

<template>
  <div>
    <h3 class="mb-3">Danh sách bài viết</h3>

    <div
      v-for="(post, index) in posts"
      :key="index"
      class="card mb-3 shadow-sm"
      :class="index % 2 === 0 ? 'border-primary' : 'border-secondary'"
      :style="{ backgroundColor: index % 2 === 0 ? '#f8f9fa' : '#ffffff' }"
    >
      <div class="card-body">
        <h5 class="card-title text-primary">
          {{ post.title }}
        </h5>

        <h6 class="card-subtitle mb-2 text-muted">
          {{ post.author }}
        </h6>

        <p class="card-text">
          {{ post.content }}
        </p>
      </div>
    </div>
  </div>
</template>

<script setup>
defineProps({
  posts: {
    type: Array,
    required: true
  }
})
</script>

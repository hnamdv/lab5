<template>
  <div class="card shadow mb-4">
    <div class="card-header bg-primary text-white">
      <h4 class="mb-0">Tạo bài viết mới</h4>
    </div>

    <div class="card-body">
      <div class="mb-3">
        <label class="form-label">Tiêu đề bài viết</label>
        <input
          v-model="title"
          class="form-control"
          placeholder="Nhập tiêu đề"
        />
      </div>

      <div class="mb-3">
        <label class="form-label">Tác giả</label>
        <input
          v-model="author"
          class="form-control"
          placeholder="Nhập tên tác giả"
        />
      </div>

      <div class="mb-3">
        <label class="form-label">Nội dung</label>
        <textarea
          v-model="content"
          class="form-control"
          rows="4"
          placeholder="Nhập nội dung bài viết"
        ></textarea>
      </div>

      <button class="btn btn-success w-100" @click="submitPost">
        Đăng bài
      </button>
    </div>
  </div>
</template>

<script setup>
import { ref } from 'vue'

const emit = defineEmits(['add-post'])

const title = ref('')
const author = ref('')
const content = ref('')

const submitPost = () => {
  if (!title.value || !author.value || !content.value) return

  emit('add-post', {
    title: title.value,
    author: author.value,
    content: content.value
  })

  title.value = ''
  author.value = ''
  content.value = ''
}
</script>

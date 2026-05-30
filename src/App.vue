<template>
  <div class="container py-5">
    <h1 class="mb-4">Моя коллекция книг</h1>

    <!-- Add form -->
    <div class="card mb-4">
      <div class="card-body">
        <h5 class="card-title mb-3">Добавить книгу</h5>
        <div class="row g-3">
          <div class="col-md-6">
            <input
              v-model="form.title"
              type="text"
              class="form-control"
              placeholder="Название *"
            />
          </div>
          <div class="col-md-6">
            <input
              v-model="form.author"
              type="text"
              class="form-control"
              placeholder="Автор"
            />
          </div>
          <div class="col-12">
            <textarea
              v-model="form.description"
              class="form-control"
              rows="2"
              placeholder="Описание"
            ></textarea>
          </div>
          <div class="col-12">
            <input
              v-model="form.photo"
              type="url"
              class="form-control"
              placeholder="Ссылка на обложку (URL)"
            />
          </div>
          <div class="col-12">
            <button
              class="btn btn-primary"
              :disabled="!form.title.trim()"
              @click="addBook"
            >
              Добавить
            </button>
          </div>
        </div>
      </div>
    </div>

    <!-- Controls -->
    <div class="d-flex align-items-center gap-3 mb-4" v-if="books.length">
      <span class="text-muted">Сортировка:</span>
      <select v-model="sortBy" class="form-select w-auto">
        <option value="date">По дате добавления</option>
        <option value="title">По названию</option>
        <option value="author">По автору</option>
      </select>
      <button class="btn btn-sm btn-outline-secondary" @click="sortDir = sortDir === 'asc' ? 'desc' : 'asc'">
        {{ sortDir === 'asc' ? '↑ А–Я' : '↓ Я–А' }}
      </button>
      <span class="ms-auto text-muted">{{ books.length }} {{ plural(books.length) }}</span>
    </div>

    <!-- Empty state -->
    <p v-if="!books.length" class="text-muted">Коллекция пока пустая. Добавьте первую книгу!</p>

    <!-- Cards -->
    <div class="row g-4">
      <div
        v-for="book in sortedBooks"
        :key="book.id"
        class="col-sm-6 col-md-4 col-lg-3"
      >
        <div class="card h-100">
          <img
            v-if="book.photo"
            :src="book.photo"
            class="card-img-top"
            style="height: 200px; object-fit: cover;"
            :alt="book.title"
            @error="book.photo = ''"
          />
          <div v-else class="bg-light d-flex align-items-center justify-content-center" style="height: 200px;">
            <span class="text-muted fs-1">📚</span>
          </div>
          <div class="card-body d-flex flex-column">
            <h6 class="card-title mb-1">{{ book.title }}</h6>
            <p v-if="book.author" class="text-muted small mb-2">{{ book.author }}</p>
            <p v-if="book.description" class="card-text small flex-grow-1">{{ book.description }}</p>
            <button
              class="btn btn-sm btn-outline-danger mt-3 align-self-start"
              @click="removeBook(book.id)"
            >
              Удалить
            </button>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, computed } from 'vue'

const books = ref([])
const sortBy = ref('date')
const sortDir = ref('asc')

const form = ref({ title: '', author: '', description: '', photo: '' })

function addBook() {
  if (!form.value.title.trim()) return
  books.value.push({
    id: Date.now(),
    title: form.value.title.trim(),
    author: form.value.author.trim(),
    description: form.value.description.trim(),
    photo: form.value.photo.trim(),
    date: Date.now()
  })
  form.value = { title: '', author: '', description: '', photo: '' }
}

function removeBook(id) {
  books.value = books.value.filter(b => b.id !== id)
}

const sortedBooks = computed(() => {
  return [...books.value].sort((a, b) => {
    let va = a[sortBy.value] ?? ''
    let vb = b[sortBy.value] ?? ''
    if (typeof va === 'string') va = va.toLowerCase()
    if (typeof vb === 'string') vb = vb.toLowerCase()
    if (va < vb) return sortDir.value === 'asc' ? -1 : 1
    if (va > vb) return sortDir.value === 'asc' ? 1 : -1
    return 0
  })
})

function plural(n) {
  if (n % 10 === 1 && n % 100 !== 11) return 'книга'
  if ([2,3,4].includes(n % 10) && ![12,13,14].includes(n % 100)) return 'книги'
  return 'книг'
}
</script>

<!--Junior Ntsika Tshuma u25571258-->
<template>
  <div class="container">
    <h1>My Blog</h1>

    <div class="filter">
      <select v-model="selectedCategory" @change="filterPosts">
        <option value="">All Categories</option>
        <option v-for="category in categories" :key="category" :value="category">
          {{ category }}
        </option>
      </select>
    </div>

    <div class="posts">
      <div v-for="post in filteredPosts" :key="post.documentId" class="post-card">
        <h2>{{ post.title }}</h2>
        <p class="author">By {{ post.author }}</p>
        <p class="category">{{ post.category }}</p>
        <p class="snippet">{{ post.snippet }}</p>
        <NuxtLink :to="`/posts/${post.documentId}`">Read More →</NuxtLink>
      </div>
    </div>
  </div>
</template>

<script setup>
const posts = ref([])
const selectedCategory = ref('')

const { data } = await useFetch('http://localhost:1337/api/posts')
posts.value = data.value?.data || []

const categories = computed(() => {
  return [...new Set(posts.value.map(p => p.category))]
})

const filteredPosts = computed(() => {
  if (!selectedCategory.value) return posts.value
  return posts.value.filter(p => p.category === selectedCategory.value)
})
</script>

<style scoped>
.container { max-width: 900px; margin: 0 auto; padding: 2rem; background: #f5f0e8; min-height: 100vh; }
h1 { font-size: 2.5rem; margin-bottom: 1.5rem; color: #3b2f2f; }
.filter { margin-bottom: 2rem; }
select { padding: 0.5rem 1rem; font-size: 1rem; border-radius: 8px; border: 1px solid #c8b89a; background: #fff; color: #3b2f2f; }
.posts { display: grid; grid-template-columns: repeat(auto-fill, minmax(280px, 1fr)); gap: 1.5rem; }
.post-card { background: #fff; border-radius: 12px; padding: 1.5rem; box-shadow: 0 2px 8px rgba(0,0,0,0.08); border-left: 4px solid #4a7c59; }
.post-card h2 { font-size: 1.2rem; margin-bottom: 0.5rem; color: #3b2f2f; }
.author { color: #7a6652; font-size: 0.9rem; margin-bottom: 0.3rem; }
.category { display: inline-block; background: #d4e8d4; color: #4a7c59; padding: 0.2rem 0.6rem; border-radius: 20px; font-size: 0.8rem; margin-bottom: 0.8rem; }
.snippet { font-size: 0.95rem; color: #5a4a3a; margin-bottom: 1rem; }
a { color: #4a7c59; font-weight: bold; text-decoration: none; }
a:hover { text-decoration: underline; }
</style>
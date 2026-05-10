<!--Junior Ntsika Tshuma u25571258-->
<template>
  <div class="container">
    <NuxtLink to="/" class="back">← Back to Home</NuxtLink>
    <h1>Search Posts</h1>

    <input
      v-model="query"
      type="text"
      placeholder="Search by title or author..."
      class="search-input"
    />

    <div class="posts">
      <div v-for="post in filteredPosts" :key="post.documentId" class="post-card">
        <h2>{{ post.title }}</h2>
        <p class="author">By {{ post.author }}</p>
        <p class="category">{{ post.category }}</p>
        <p class="snippet">{{ post.snippet }}</p>
        <NuxtLink :to="`/posts/${post.documentId}`">Read More →</NuxtLink>
      </div>

      <p v-if="filteredPosts.length === 0 && query" class="no-results">
        No posts found for "{{ query }}"
      </p>
    </div>
  </div>
</template>

<script setup>
const query = ref('')
const { data } = await useFetch('http://localhost:1337/api/posts')
const posts = computed(() => data.value?.data || [])

const filteredPosts = computed(() => {
  if (!query.value) return posts.value
  const q = query.value.toLowerCase()
  return posts.value.filter(p =>
    p.title.toLowerCase().includes(q) ||
    p.author.toLowerCase().includes(q)
  )
})
</script>

<style scoped>
.container { max-width: 900px; margin: 0 auto; padding: 2rem; background: #f5f0e8; min-height: 100vh; }
.back { color: #4a7c59; text-decoration: none; font-weight: bold; display: inline-block; margin-bottom: 1.5rem; }
.back:hover { text-decoration: underline; }
h1 { font-size: 2.5rem; color: #3b2f2f; margin-bottom: 1.5rem; }
.search-input { width: 100%; padding: 0.75rem 1rem; font-size: 1rem; border-radius: 8px; border: 1px solid #c8b89a; background: #fff; color: #3b2f2f; margin-bottom: 2rem; box-sizing: border-box; }
.posts { display: grid; grid-template-columns: repeat(auto-fill, minmax(280px, 1fr)); gap: 1.5rem; }
.post-card { background: #fff; border-radius: 12px; padding: 1.5rem; box-shadow: 0 2px 8px rgba(0,0,0,0.08); border-left: 4px solid #4a7c59; }
.post-card h2 { font-size: 1.2rem; margin-bottom: 0.5rem; color: #3b2f2f; }
.author { color: #7a6652; font-size: 0.9rem; margin-bottom: 0.3rem; }
.category { display: inline-block; background: #d4e8d4; color: #4a7c59; padding: 0.2rem 0.6rem; border-radius: 20px; font-size: 0.8rem; margin-bottom: 0.8rem; }
.snippet { font-size: 0.95rem; color: #5a4a3a; margin-bottom: 1rem; }
a { color: #4a7c59; font-weight: bold; text-decoration: none; }
a:hover { text-decoration: underline; }
.no-results { color: #7a6652; font-style: italic; }
</style>
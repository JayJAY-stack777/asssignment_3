<!--Junior Ntsika Tshuma u25571258-->
<template>
  <div class="container">
    <NuxtLink to="/" class="back">← Back to Home</NuxtLink>

    <div v-if="post">
      <h1>{{ post.title }}</h1>
      <p class="meta">By {{ post.author }} · {{ post.category }}</p>
      <div class="content">
        <div v-for="(block, index) in post.content" :key="index">
          <p v-if="block.type === 'paragraph'">
            <span v-for="(child, i) in block.children" :key="i" :class="{ bold: child.bold, italic: child.italic }">
              {{ child.text }}
            </span>
          </p>
          <h2 v-else-if="block.type === 'heading' && block.level === 2">
            <span v-for="(child, i) in block.children" :key="i">{{ child.text }}</span>
          </h2>
          <h3 v-else-if="block.type === 'heading' && block.level === 3">
            <span v-for="(child, i) in block.children" :key="i">{{ child.text }}</span>
          </h3>
          <ul v-else-if="block.type === 'list' && block.format === 'unordered'">
            <li v-for="(item, i) in block.children" :key="i">
              <span v-for="(child, j) in item.children" :key="j">{{ child.text }}</span>
            </li>
          </ul>
          <ol v-else-if="block.type === 'list' && block.format === 'ordered'">
            <li v-for="(item, i) in block.children" :key="i">
              <span v-for="(child, j) in item.children" :key="j">{{ child.text }}</span>
            </li>
          </ol>
          <blockquote v-else-if="block.type === 'quote'">
            <span v-for="(child, i) in block.children" :key="i">{{ child.text }}</span>
          </blockquote>
        </div>
      </div>
    </div>

    <div v-else>
      <p>Post not found.</p>
    </div>
  </div>
</template>

<script setup>
const route = useRoute()
const { data } = await useFetch(`http://localhost:1337/api/posts/${route.params.id}`)
const post = computed(() => {
  const d = data.value?.data
  if (!d) return null
  return { ...d, content: d.Content }
})
</script>

<style scoped>
.container { max-width: 800px; margin: 0 auto; padding: 2rem; background: #f5f0e8; min-height: 100vh; }
.back { color: #4a7c59; text-decoration: none; font-weight: bold; display: inline-block; margin-bottom: 1.5rem; }
.back:hover { text-decoration: underline; }
h1 { font-size: 2rem; color: #3b2f2f; margin-bottom: 0.5rem; }
h2 { font-size: 1.5rem; color: #3b2f2f; margin: 1.5rem 0 0.5rem; }
h3 { font-size: 1.2rem; color: #3b2f2f; margin: 1.2rem 0 0.4rem; }
.meta { color: #7a6652; font-size: 0.95rem; margin-bottom: 2rem; border-bottom: 2px solid #c8b89a; padding-bottom: 1rem; }
.content { color: #3b2f2f; line-height: 1.8; font-size: 1.05rem; }
.content p { margin-bottom: 1rem; }
.bold { font-weight: bold; }
.italic { font-style: italic; }
blockquote { border-left: 4px solid #4a7c59; margin: 1rem 0; padding: 0.5rem 1rem; background: #e8f0e8; color: #3b2f2f; border-radius: 0 8px 8px 0; }
ul, ol { padding-left: 1.5rem; margin-bottom: 1rem; }
li { margin-bottom: 0.4rem; color: #3b2f2f; }
</style>
<!--Junior Ntsika Tshuma u25571258-->
<template>
  <nav class="navbar">
    <NuxtLink to="/" class="brand"> My Blog</NuxtLink>
    <div class="links">
      <NuxtLink to="/">Home</NuxtLink>
      <NuxtLink to="/search">Search</NuxtLink>
    </div>
  </nav>
</template>

<style scoped>
.navbar { display: flex; justify-content: space-between; align-items: center; padding: 1rem 2rem; background: #3b2f2f; color: #f5f0e8; }
.brand { font-size: 1.3rem; font-weight: bold; color: #f5f0e8; text-decoration: none; }
.links { display: flex; gap: 1.5rem; }
.links a { color: #c8b89a; text-decoration: none; font-weight: 500; }
.links a:hover { color: #f5f0e8; }
.links a.router-link-active { color: #4a7c59; font-weight: bold; }
</style>
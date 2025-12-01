<template>
  <header class="header">
    <div class="header-inner">
      <h1 class="logo">My SPA (Lab 3)</h1>

      <nav class="nav">
        <RouterLink to="/" class="nav-link" active-class="nav-link-active">
          Home
        </RouterLink>
        <RouterLink to="/items" class="nav-link" active-class="nav-link-active">
          Catalog
        </RouterLink>
      </nav>
    </div>
  </header>
</template>

<script setup>
import { RouterLink } from 'vue-router';
</script>

<style scoped>
.header {
  background: #0f172a;
  color: #e5e7eb;
}

.header-inner {
  max-width: 960px;
  margin: 0 auto;
  padding: 0.75rem 1rem;
  display: flex;
  align-items: center;
  justify-content: space-between;
}

.logo {
  font-size: 1.1rem;
  margin: 0;
}

.nav {
  display: flex;
  gap: 0.75rem;
}

.nav-link {
  text-decoration: none;
  font-size: 0.95rem;
  padding: 0.3rem 0.8rem;
  border-radius: 999px;
  color: #e5e7eb;
  transition: background 0.15s;
}

.nav-link:hover {
  background: rgba(148, 163, 184, 0.35);
}

.nav-link-active {
  background: #e5e7eb;
  color: #0f172a;
}
</style>
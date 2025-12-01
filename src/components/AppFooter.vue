<template>
  <footer class="footer">
    <div class="footer-inner">
      <p>© {{ year }} My SPA (Vue 3 + Vite)</p>
    </div>
  </footer>
</template>

<script setup>
const year = new Date().getFullYear();
</script>

<style scoped>
.footer {
  border-top: 1px solid #e5e7eb;
  background: #f9fafb;
}

.footer-inner {
  max-width: 960px;
  margin: 0 auto;
  padding: 0.75rem 1rem 1rem;
  font-size: 0.85rem;
  color: #6b7280;
}
</style>
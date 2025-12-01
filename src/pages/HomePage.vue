<template>
  <section>
    <h2>Головна сторінка</h2>
    <p class="lead">
      Це односторінковий застосунок (SPA), створений на Vue 3 + Vite.
      Він демонструє базову маршрутизацію та роботу зі статичними даними.
    </p>

    <h3>Що всередині?</h3>
    <ul class="info-list">
      <li>Головна сторінка з описом</li>
      <li>Каталог проєктів</li>
      <li>Детальна сторінка кожного проєкту</li>
      <li>Спільний Layout (хедер + футер)</li>
      <li>Навігація без перезавантаження сторінки</li>
    </ul>
  </section>
</template>

<script setup></script>

<style scoped>
.lead {
  margin-bottom: 1rem;
}
.info-list {
  padding-left: 1.2rem;
  margin-bottom: 1rem;
}
</style>
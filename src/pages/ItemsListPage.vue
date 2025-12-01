<template>
  <section>
    <h2>Каталог проєктів</h2>
    <p class="subtitle">
      Це список невеликих, але реальних навчальних та практичних проєктів.
    </p>

    <ul class="items-list">
      <li v-for="item in items" :key="item.id" class="item-card">
        <h3>{{ item.title }}</h3>
        <p class="short">{{ item.shortDescription }}</p>

        <RouterLink :to="`/items/${item.id}`" class="details-link">
          Переглянути деталі →
        </RouterLink>
      </li>
    </ul>
  </section>
</template>

<script setup>
import { items } from '../data/items';
import { RouterLink } from 'vue-router';
</script>

<style scoped>
h2 {
  font-size: 1.5rem;
  margin-bottom: 0.6rem;
}

.subtitle {
  margin-bottom: 1rem;
  color: #4b5563;
}

.items-list {
  list-style: none;
  padding: 0;
  display: grid;
  gap: 1rem;
}

.item-card {
  padding: 1rem;
  border: 1px solid #e5e7eb;
  border-radius: 10px;
  background: #ffffff;
  transition: 0.2s;
}

.item-card:hover {
  transform: translateY(-3px);
  box-shadow: 0px 4px 12px rgba(0,0,0,0.05);
}

.short {
  margin: 0.4rem 0 0.8rem;
  color: #4b5563;
}

.details-link {
  font-weight: 500;
  text-decoration: none;
}
</style>
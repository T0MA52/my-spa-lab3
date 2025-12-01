<template>
  <section v-if="item">
    <h2>{{ item.title }}</h2>
    <p class="id">ID проєкту: {{ item.id }}</p>

    <pre class="description">{{ formattedDescription }}</pre>

    <RouterLink to="/items" class="back-link">← Повернутися до списку</RouterLink>
  </section>

  <section v-else>
    <h2>Проєкт не знайдено</h2>
    <p>Можливо, такого ID не існує.</p>
    <RouterLink to="/items" class="back-link">← Назад</RouterLink>
  </section>
</template>

<script setup>
import { computed } from 'vue';
import { useRoute } from 'vue-router';
import { items } from '../data/items';

const route = useRoute();

const item = computed(() =>
  items.find(i => i.id === route.params.id)
);

const formattedDescription = computed(() =>
  item.value?.description.trim()
);
</script>

<style scoped>
h2 {
  font-size: 1.6rem;
  margin-bottom: 0.3rem;
}

.id {
  font-size: 0.9rem;
  color: #6b7280;
  margin-bottom: 1rem;
}

.description {
  white-space: pre-wrap;
  font-family: inherit;
  line-height: 1.45;
  background: #f9fafb;
  padding: 1rem;
  border-radius: 10px;
  border: 1px solid #e5e7eb;
  margin-bottom: 1.5rem;
}

.back-link {
  text-decoration: none;
  font-size: 0.95rem;
}
</style>
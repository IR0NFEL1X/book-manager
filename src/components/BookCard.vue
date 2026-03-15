<template>
  <div :class="['book-card', { read: book.completed, favorite: book.favorite }]">
    <div class="info">
      <h4>{{ book.title }}</h4>
      <p>{{ book.author }}</p>
    </div>
    <div class="actions">
      <button @click="$emit('toggle')" class="btn-action">
        {{ book.completed ? 'Прочитано' : 'Прочитать' }}
      </button>
      <button @click="$emit('toggle-fav')" :class="['btn-fav', { active: book.favorite }]">
        {{ book.favorite ? '♥' : '♡' }}
      </button>
      <button @click="$emit('delete')" class="btn-del">✕</button>
    </div>
  </div>
</template>

<script setup>
defineProps(['book']);
defineEmits(['toggle', 'delete', 'rate', 'toggle-fav']);
</script>

<style scoped>
.book-card { border: 1px solid #eee; padding: 15px; margin-bottom: 10px; border-radius: 8px; display: flex; justify-content: space-between; }
.btn-action, .btn-fav, .btn-del {
  background: #eee;
  border: 1px solid #ccc;
  padding: 5px 10px;
  margin-left: 5px;
  cursor: pointer;
  color: #000; 
}
.btn-fav.active { color: #e94560; }
.btn-del { color: #000; background: #ffcccc; }
</style>
<template>
  <div class="add-form">
    <h3>Добавить книгу</h3>
    <form @submit.prevent="handleSubmit">
      <input v-model="form.title" placeholder="Название" required />
      <input v-model="form.author" placeholder="Автор" required />
      <select v-model="form.genre" required>
        <option value="">Жанр</option>
        <option>Роман</option>
        <option>Фантастика</option>
        <option>Детектив</option>
      </select>
      <button type="submit" class="btn-submit">Добавить</button>
    </form>
  </div>
</template>

<script setup>
import { ref } from 'vue';
const emit = defineEmits(['add-book']);
const form = ref({ title: '', author: '', genre: '' });

const handleSubmit = () => {
  emit('add-book', { ...form.value });
  form.value = { title: '', author: '', genre: '' };
};
</script>

<style scoped>
.add-form { background: #f9f9f9; padding: 15px; border-radius: 8px; }
input, select { margin-right: 10px; padding: 5px; color: #000; }
.btn-submit { 
  background: #d4a853; 
  color: #000;
  border: none;
  padding: 6px 15px;
  cursor: pointer;
  border-radius: 4px;
}
</style>
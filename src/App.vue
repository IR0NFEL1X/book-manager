<template>
  <div class="container">
    <h1>Моя библиотека</h1>
    
    <AddBookForm @add-book="addBook" />
    
    <BookFilters 
      v-model:searchQuery="searchQuery"
      v-model:currentFilter="currentFilter"
      :options="filterOptions"
    />

    <div class="list">
      <BookCard 
        v-for="book in filteredBooks" :key="book.id" :book="book"
        @toggle="toggleBook(book.id)"
        @toggle-fav="toggleFavorite(book.id)"
        @delete="deleteBook(book.id)"
        @rate="rateBook(book.id, $event)"
      />
    </div>
  </div>
</template>

<script setup>
import { ref, computed, watch } from 'vue';
import AddBookForm from './components/AddBookForm.vue';
import BookCard from './components/BookCard.vue';
import BookFilters from './components/BookFilters.vue';

const books = ref(JSON.parse(localStorage.getItem('my_books') || '[]'));
const searchQuery = ref('');
const currentFilter = ref('all');

const filterOptions = [
  { value: 'all', label: 'Все' },
  { value: 'read', label: 'Прочитанные' },
  { value: 'favorites', label: 'Избранные' }
];

// Сохранение в память
watch(books, (newVal) => {
  localStorage.setItem('my_books', JSON.stringify(newVal));
}, { deep: true });

const addBook = (data) => {
  books.value.push({ id: Date.now(), ...data, completed: false, favorite: false, rating: 0 });
};

const toggleBook = (id) => {
  const b = books.value.find(x => x.id === id);
  if (b) b.completed = !b.completed;
};

const toggleFavorite = (id) => {
  const b = books.value.find(x => x.id === id);
  if (b) b.favorite = !b.favorite;
};

const deleteBook = (id) => {
  books.value = books.value.filter(x => x.id !== id);
};

const rateBook = (id, r) => {
  const b = books.value.find(x => x.id === id);
  if (b) b.rating = r;
};

const filteredBooks = computed(() => {
  return books.value.filter(b => {
    const matchesSearch = b.title.toLowerCase().includes(searchQuery.value.toLowerCase());
    if (currentFilter.value === 'read') return b.completed && matchesSearch;
    if (currentFilter.value === 'favorites') return b.favorite && matchesSearch;
    return matchesSearch;
  });
});
</script>
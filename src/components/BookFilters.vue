<template>
  <div class="filters">
    <input 
      :value="searchQuery" 
      @input="$emit('update:searchQuery', $event.target.value)"
      type="text" 
      placeholder="🔍 Поиск..." 
      class="search-input" 
    />
    <div class="filter-btns">
      <button 
        v-for="opt in options" 
        :key="opt.value" 
        :class="['filter-btn', { active: currentFilter === opt.value }]"
        @click="$emit('update:currentFilter', opt.value)"
      >
        {{ opt.label }}
      </button>
    </div>
  </div>
</template>

<script setup>
defineProps(['searchQuery', 'currentFilter', 'options']);
defineEmits(['update:searchQuery', 'update:currentFilter']);
</script>

<style scoped>
.filters { margin: 20px 0; display: flex; flex-direction: column; gap: 10px; }
.search-input { padding: 10px; border-radius: 8px; border: 1px solid #ccc; width: 100%; color: #000; }
.filter-btns { display: flex; gap: 8px; flex-wrap: wrap; }
.filter-btn { 
  padding: 6px 12px; 
  border-radius: 15px; 
  border: 1px solid #d4a853; 
  cursor: pointer; 
  background: white; 
  color: #000; 
}
.filter-btn.active { 
  background: #d4a853; 
  color: #000; 
  font-weight: bold;
}
</style>
<script setup>
defineProps({
  searchQuery: String,
  sortBy: String
});

const emit = defineEmits(['search', 'sort', 'reset']);

const sortOptions = [
  { value: '', label: 'Без сортировки' },
  { value: 'name', label: 'По названию (А-Я)' },
  { value: '-name', label: 'По названию (Я-А)' },
  { value: 'rating', label: 'По рейтингу' }
];

function handleInput(e) {
  emit('search', e.target.value);
}
</script>

<template>
  <div class="search-container">
    <div class="search-group">
      <div class="search-input-wrapper">
         <svg class="search-icon" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg">
          <path d="M11 19C15.4183 19 19 15.4183 19 11C19 6.58172 15.4183 3 11 3C6.58172 3 3 6.58172 3 11C3 15.4183 6.58172 19 11 19Z" 
                stroke="currentColor" 
                stroke-width="2"
                stroke-linecap="round"/>
          <path d="M21 21L16.65 16.65" 
                stroke="currentColor" 
                stroke-width="2"
                stroke-linecap="round"/>
        </svg>
        <input
          :value="searchQuery"
          @input="handleInput"
          placeholder="Поиск рецептов..."
          class="search-input"
        />
        <button 
          v-if="searchQuery" 
          @click="$emit('reset')"
          class="clear-btn"
        >
          ×
        </button>
      </div>
      
      <select
        :value="sortBy"
        @change="$emit('sort', $event.target.value)"
        class="sort-select"
      >
        <option 
          v-for="option in sortOptions" 
          :key="option.value" 
          :value="option.value"
        >
          {{ option.label }}
        </option>
      </select>
    </div>
  </div>
</template>

<style scoped>
.search-container {
    max-width: 1400px;
    margin: 15px auto;
    padding: 0 20px;
}

.header-search {
    position: relative;
    margin-bottom: 15px;
}

.search-input-wrapper {
    position: relative;
    display: flex;
    align-items: center;
}

.search-icon {
    position: absolute;
    left: 12px;
    width: 20px;
    height: 20px;
    color: #777;
}

.search-input {
    width: 100%;
    padding: 10px 15px 10px 40px;
    border: 1px solid #e0e0e0;
    border-radius: 25px;
    font-size: 0.95rem;
    transition: all 0.3s;
    background-color: #f9f9f9;
}

.search-input:focus {
    outline: none;
    border-color: #4CAF50;
    background-color: white;
    box-shadow: 0 0 0 2px rgba(76, 175, 80, 0.2);
}

.clear-search {
    position: absolute;
    right: 12px;
    background: none;
    border: none;
    color: #777;
    font-size: 1.2rem;
    cursor: pointer;
    padding: 0 5px;
}

.sort-container {
  min-width: 200px;
}

.sort-select {
    padding: 8px 12px;
    border-radius: 20px;
    border: 1px solid #e0e0e0;
    background-color: #f5f5f5;
    font-size: 15px;
    cursor: pointer;
    transition: all 0.2s;
    margin-top: 10px;
}

.sort-select:hover {
    background-color: #e0e0e0;
}

.sort-select:focus {
    outline: none;
    border-color: #4CAF50;
    background-color: white;
    box-shadow: 0 0 0 2px rgba(76, 175, 80, 0.2);
}

@media (max-width: 768px) {
  .header-controls {
    flex-direction: column;
    align-items: stretch;
  }
  
  .sort-container {
    width: 100%;
  }
}
</style>
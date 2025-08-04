<script setup>
import { ref, onMounted } from 'vue';
import axios from 'axios';

import Search from '../components/Search.vue';
import TableCard from '../components/TableCard.vue';

const recipes = ref([]);
  const loading = ref(true);
  const searchQuery = ref('');
  const sortBy = ref('');
  const debounceTimeout = ref(null);

  async function fetchRecipes() {
    loading.value = true;
    try {
      const params = new URLSearchParams();
      
      if (searchQuery.value) {
        params.append('name', `*${searchQuery.value}*`);
      }
      
      if (sortBy.value) {
        params.append('sortBy', sortBy.value);
      }
      
      const url = `https://38bbfaeb8852096b.mokky.dev/card${params.toString() ? `?${params}` : ''}`;
      const response = await axios.get(url);
      recipes.value = response.data;
    } catch (err) {
      console.error("Ошибка загрузки рецептов:", err);
    } finally {
      loading.value = false;
    }
  }

  function handleSearch(query) {
    searchQuery.value = query;
    clearTimeout(debounceTimeout.value);
    debounceTimeout.value = setTimeout(fetchRecipes, 350);
  }

  function handleSort(sortValue) {
    sortBy.value = sortValue;
    fetchRecipes();
  }

  function resetSearch() {
    searchQuery.value = '';
    sortBy.value = '';
    fetchRecipes();
  }

  onMounted(fetchRecipes);

</script>



<template>
    <Search 
        :search-query="searchQuery"
        :sort-by="sortBy"
        @search="handleSearch"
        @sort="handleSort"
        @reset="resetSearch"
    />
    
    <TableCard 
        v-if="!loading" 
        :recipes="recipes" 
    />
    
    <p v-else>Загрузка рецептов...</p>
    
    <div 
        v-if="!loading && !recipes.length" 
        class="no-results"
    >
        Рецептов не найдено. Попробуйте изменить параметры поиска.
    </div>
</template>
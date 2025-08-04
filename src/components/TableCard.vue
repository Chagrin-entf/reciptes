<script setup>
import CardRecipes from './CardRecipes.vue';

const props = defineProps({
  recipes: {
    type: Array,
    required: true,
    default: () => []
  }
});
</script>

<template>
  <div class="recipes-container">
    <div class="recipes-grid">
      <CardRecipes 
        v-for="recipe in recipes" 
        :key="recipe.id" 
        :recipe="recipe" 
      />
    </div>
  </div>
</template>

<style scoped>
.recipes-container {
    width: 100%;
    display: flex;
    justify-content: center;
    padding: 20px 0;
}

.recipes-grid {
    display: grid;
    grid-template-columns: repeat(4, minmax(200px, 1fr));
    gap: 24px;
    max-width: 1400px;
    width: 100%;
    padding: 0 20px;
}

@media (max-width: 1200px) {
  .recipes-grid {
    grid-template-columns: repeat(3, minmax(200px, 1fr));
  }
}

@media (max-width: 900px) {
  .recipes-grid {
    grid-template-columns: repeat(2, minmax(200px, 1fr));
  }
}

@media (max-width: 600px) {
  .recipes-grid {
    grid-template-columns: 1fr;
    max-width: 400px;
  }
}
</style>
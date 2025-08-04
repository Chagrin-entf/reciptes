<script setup>
import { ref, onMounted } from 'vue'
import { useRoute } from 'vue-router'
import axios from 'axios'

const route = useRoute()
const recipe = ref(null)
const loading = ref(true)
const error = ref(null)

const fetchRecipe = async () => {
  loading.value = true
  error.value = null
  
  try {
    const response = await axios.get(
      `https://38bbfaeb8852096b.mokky.dev/card/${route.params.id}`
    )
    recipe.value = response.data
  } catch (err) {
    console.error('Ошибка при загрузке рецепта:', err)
    error.value = 'Не удалось загрузить рецепт. Пожалуйста, попробуйте позже.'
  } finally {
    loading.value = false
  }
}

onMounted(fetchRecipe)
</script>

<template>
  <div class="recipe-detail-container">
    
    <div v-if="loading" class="loading-state">
      <div class="spinner"></div>
      <p>Загружаем рецепт...</p>
    </div>


    <div v-else-if="error" class="error-state">
      <div class="error-icon">!</div>
      <p class="error-message">{{ error }}</p>
      <button @click="fetchRecipe" class="retry-button">
        Попробовать снова
      </button>
    </div>

  
    <div v-else-if="!recipe" class="not-found">
      <h2>Рецепт не найден</h2>
      <p>Извините, запрашиваемый рецепт не существует.</p>
      <router-link to="/" class="home-link">
        Вернуться на главную
      </router-link>
    </div>

    <div v-else class="recipe-content">
      <div class="recipe-header">
        <h1 class="recipe-title">{{ recipe.name }}</h1>
        <div class="image-container">
          <img 
            :src="recipe.image || '/placeholder-recipe.jpg'" 
            :alt="recipe.name" 
            class="recipe-image"
          />
        </div>
      </div>

      <div class="recipe-body">
        <section class="description-section">
          <h2 class="section-title">Описание</h2>
          <p class="recipe-description">{{ recipe.description }}</p>
        </section>

        <div class="details-grid">
          <section class="ingredients-section">
            <h2 class="section-title">Ингредиенты</h2>
            <ul class="ingredients-list">
              <li 
                v-for="(ingredient, index) in recipe.ingredients" 
                :key="index"
                class="ingredient-item"
              >
                {{ ingredient }}
              </li>
            </ul>
          </section>

          <section class="steps-section">
            <h2 class="section-title">Детальное описание</h2>
             <p class="recipe-description">{{ recipe.detailDescription }}</p>
          </section>
        </div>
      </div>

      <div class="action-buttons">
        <button @click="$router.go(-1)" class="back-button">
          Назад к рецептам
        </button>
      </div>
    </div>
  </div>
</template>

<style scoped>
.recipe-detail-container {
  max-width: 1200px;
  margin: 0 auto;
  padding: 20px;
}

.loading-state {
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  min-height: 300px;
  gap: 20px;
}

.spinner {
  width: 50px;
  height: 50px;
  border: 5px solid #f3f3f3;
  border-top: 5px solid #42b983;
  border-radius: 50%;
  animation: spin 1s linear infinite;
}

@keyframes spin {
  0% { transform: rotate(0deg); }
  100% { transform: rotate(360deg); }
}

.error-state {
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  min-height: 300px;
  gap: 15px;
}

.error-icon {
  width: 50px;
  height: 50px;
  background-color: #ff4444;
  color: white;
  border-radius: 50%;
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 24px;
  font-weight: bold;
}

.error-message {
  color: #ff4444;
  text-align: center;
  max-width: 500px;
}

.not-found {
  text-align: center;
  padding: 50px 20px;
}

.recipe-header {
  margin-bottom: 30px;
  text-align: center;
}

.recipe-title {
  font-size: 2.2rem;
  color: #333;
  margin-bottom: 20px;
}

.image-container {
  max-height: 500px;
  overflow: hidden;
  border-radius: 12px;
  box-shadow: 0 4px 12px rgba(0, 0, 0, 0.1);
}

.recipe-image {
  width: 100%;
  height: auto;
  object-fit: cover;
}

.recipe-body {
  background: white;
  border-radius: 12px;
  padding: 30px;
  box-shadow: 0 2px 8px rgba(0, 0, 0, 0.05);
  margin-bottom: 30px;
}

.details-grid {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 40px;
  margin-top: 30px;
}

.section-title {
  font-size: 1.5rem;
  color: #2c3e50;
  border-bottom: 2px solid #42b983;
  padding-bottom: 8px;
  margin-bottom: 20px;
}

.recipe-description {
  font-size: 1.1rem;
  line-height: 1.6;
  color: #555;
}

.ingredients-list,
.steps-list {
  padding-left: 20px;
}

.ingredient-item,
.step-item {
  margin-bottom: 10px;
  line-height: 1.6;
  font-size: 1.1rem;
}

.action-buttons {
  display: flex;
  justify-content: center;
}

.back-button,
.retry-button,
.home-link {
  padding: 12px 24px;
  background-color: #42b983;
  color: white;
  border: none;
  border-radius: 6px;
  cursor: pointer;
  font-size: 1rem;
  text-decoration: none;
  transition: background-color 0.2s;
}

.back-button:hover,
.home-link:hover {
  background-color: #369f6b;
}

.retry-button {
  background-color: #ff4444;
}

.retry-button:hover {
  background-color: #cc0000;
}

@media (max-width: 768px) {
  .details-grid {
    grid-template-columns: 1fr;
  }
  
  .recipe-body {
    padding: 20px;
  }
  
  .recipe-title {
    font-size: 1.8rem;
  }
}
</style>
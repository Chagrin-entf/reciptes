<script setup>
import { useRouter } from 'vue-router';

const props = defineProps({
  recipe: {
    type: Object,
    required: true,
    validator: (value) => {
      return 'id' in value && 'name' in value; 
    }
  }
});

const router = useRouter();

const viewDetails = () => {
  router.push({ name: 'RecipeDetail', params: { id: props.recipe.id } });
};
</script>

<template>
  <div class="recipe-card">
    <div class="image-wrapper" @click="viewDetails">
      <img 
        :src="recipe.image || '/placeholder-recipe.jpg'" 
        :alt="recipe.name" 
        class="recipe-image"
        loading="lazy"
      />
      <div class="image-overlay"></div>
    </div>
    
    <div class="card-content">
      <h3 class="recipe-title">{{ recipe.name }}</h3>
      <p class="recipe-description">{{ recipe.description }}</p>
      
      <div class="card-footer">
        <button class="details-button" @click.stop="viewDetails">
          <span @click.stop="viewDetails">Подробнее</span>
          <svg 
            width="18" 
            height="18" 
            viewBox="0 0 24 24" 
            fill="none" 
            xmlns="http://www.w3.org/2000/svg"
            @click.stop="viewDetails"
          >
            <path d="M9 18L15 12L9 6" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"/>
          </svg>
        </button>
      </div>
    </div>
  </div>
</template>

<style scoped>
.recipe-card {
    background: white;
    border-radius: 12px;
    overflow: hidden;
    box-shadow: 0 4px 12px rgba(0, 0, 0, 0.08);
    transition: all 0.3s ease;
    cursor: pointer;
    height: 100%;
    display: flex;
    flex-direction: column;
}

.recipe-card:hover {
    transform: scale(1.03);
    box-shadow: 0 8px 24px rgba(0, 0, 0, 0.12);
}

.image-wrapper {
    position: relative;
    width: 100%;
    padding-top: 75%; 
    overflow: hidden;
}

.recipe-image {
    position: absolute;
    top: 0;
    left: 0;
    width: 100%;
    height: 100%;
    object-fit: cover;
    transition: transform 0.5s ease;
}

.image-overlay {
    position: absolute;
    top: 0;
    left: 0;
    width: 100%;
    height: 100%;
    background: linear-gradient(to top, rgba(0,0,0,0.3), rgba(0,0,0,0.1));
}

.card-content {
    padding: 16px;
    flex-grow: 1;
    display: flex;
    flex-direction: column;
}

.recipe-title {
    font-size: 20px;
    font-weight: 600;
    margin: 0 0 8px 0;
    color: #333;
    line-height: 1.3;
    height: 55px;
}

.recipe-description {
    font-size: 15px;
    color: #666;
    margin: 0 0 16px 0;
    line-height: 1.4;
    display: -webkit-box;
    -webkit-box-orient: vertical;
    overflow: hidden;
}

.card-footer {
    margin-top: auto;
    display: flex;
    justify-content: flex-end;
}

.details-button {
    display: inline-flex;
    align-items: center;
    gap: 6px;
    background: none;
    border: none;
    color: #4CAF50;
    font-weight: 500;
    padding: 6px 12px;
    border-radius: 20px;
    cursor: pointer;
    transition: all 0.2s ease;
}

.details-button:hover {
    background: rgba(76, 175, 80, 0.1);
}

.details-button svg {
    transition: transform 0.2s ease;
}

.details-button:hover svg {
    transform: translateX(3px);
}


@media (max-width: 768px) {
.recipe-card {
    --hover-scale: 1.01;
    }

.recipe-title {
    font-size: 1.1rem;
    }

.recipe-description {
    font-size: 0.85rem;
    }
}
</style>
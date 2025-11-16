<template>
  <div class="slider">
    <div class="slider-controls">
      <button
        v-for="(slide, idx) in slides"
        :key="idx"
        :class="{ active: idx === current }"
        @click="current = idx"
      >
        {{ idx + 1 }}
      </button>
    </div>
    <AdSlide :title="slides[current].title" :text="slides[current].text" />
  </div>
</template>

<script>
import AdSlide from './AdSlide.vue';

export default {
  components: { AdSlide },
  data() {
    return {
      current: 0,
      slides: [
        { title: 'Скидка 50%', text: 'Только сегодня! Успей купить.' },
        { title: 'Новинка!', text: 'Появился новый продукт.' },
        { title: 'Бесплатная доставка', text: 'При заказе от 3000₽.' }
      ]
    };
  }
};
</script>

<style scoped>
.slider-controls {
  display: flex;
  gap: 10px;
  margin-bottom: 20px;
}
button {
  padding: 8px 16px;
  border: none;
  background: #eee;
  cursor: pointer;
  border-radius: 4px;
}
button.active {
  background: #3498db;
  color: #fff;
}
</style>

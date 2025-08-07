<script setup>
import Card from './Card.vue'
defineProps({
  items: Array,
})
</script>
<template>
  <div v-auto-animate class="grid-container">
    <Card
      v-for="item in items"
      :key="item.id"
      :id="item.id"
      :title="item.title"
      :name-author="item.nameAuthor"
      :info="item.info"
      :image-url="item.imageUrl"
      :price="item.price"
      :made-in="item.madeIn"
      :isAdded="item.isAdded"
    />
  </div>
</template>
<style lang="scss">
.grid-container {
  display: grid;
  grid-template-columns: repeat(auto-fit, 350px);
  justify-content: space-between;
  gap: 30px;
  min-height: 1000px;
  width: 100%;
  @media (max-width: 1440px) {
    grid-template-columns: repeat(auto-fit, minmax(290px, 1fr));
  }
  @media (max-width: 768px) {
    grid-template-columns: repeat(2, minmax(230px, 1fr));
  }

  @media (max-width: 690px) {
    grid-template-columns: minmax(290px, 335px);
    justify-content: center;
  }
}

.grid__item {
  width: 100%;
  max-width: 100%;
  display: flex;
  align-items: center;
  justify-content: center;
  box-sizing: border-box;
}
</style>

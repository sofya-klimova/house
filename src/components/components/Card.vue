<script setup>
const props = defineProps({
  id: Number,
  title: String,
  imageUrl: String,
  price: Number,
  nameAuthor: String,
  isAdded: Boolean,
  info: String,
  madeIn: String,
})
</script>
<template>
  <div class="grid__item">
    <div class="card">
      <div :style="{ backgroundImage: 'url(' + imageUrl + ')' }" class="card__image"></div>
      <div class="card__info">
        <p class="card__info_text-author">{{ nameAuthor }}</p>
        <h2 class="card__info_text-title">{{ title }}</h2>
        <p class="card__info_text-info">{{ info }}</p>
        <p class="card__info_price">{{ price }} руб.</p>
      </div>
      <button type="submit" class="btn"><span>В корзину</span></button>
    </div>
  </div>
</template>
<style lang="scss">
.card {
  position: relative;
  max-width: 100%;
  display: flex;
  flex-direction: column;
  justify-content: center;
  align-items: center;
  background-color: var(--light-green);
  padding: 20px 20px 30px 20px;
  box-sizing: border-box;
  @media (max-width: 560px) {
    width: 100%;
  }
  &__image {
    width: 310px;
    max-width: 100%;
    height: 422px;
    background-size: cover;
    background-position: center;
    background-repeat: no-repeat;
    margin-bottom: 20px;

    @media (max-width: 768px) {
      width: 290px;
    }
    @media (max-width: 560px) {
      height: 422px;
    }
    @media (max-width: 320px) {
      width: 250px;
      height: 250px;
    }
  }
  &__info {
    display: flex;
    flex-direction: column;
    width: 100%;
    justify-content: flex-start;
    align-items: flex-start;
    &_text-author {
      font-size: 18px;
      line-height: 100%;
      color: var(--middle-dark-gray);
      margin-bottom: 10px;
      @media (max-width: 576px) {
        font-size: 16px;
        line-height: 100%;
      }
    }
    &_text-title {
      font-size: 30px;
      line-height: 100%;
      color: var(--dark-gray);
      margin-bottom: 8px;
      @media (max-width: 576px) {
        font-size: 24px;
        line-height: 100%;
        margin-bottom: 10px;
      }
    }
    &_text-info {
      font-size: 18px;
      line-height: 21px;
      color: var(--dark-gray);
      margin-bottom: 30px;
      @media (max-width: 576px) {
        font-size: 16px;
        line-height: 100%;
      }
    }
    &_price {
      font-size: 24px;
      line-height: 28px;
      color: var(--green);
      margin-bottom: 20px;
      @media (max-width: 576px) {
        font-size: 20px;
        line-height: 100%;
        margin-bottom: 10px;
      }
    }
  }
}
</style>

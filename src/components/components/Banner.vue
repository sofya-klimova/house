<script setup></script>
<template>
  <section class="banner">
    <div class="banner-info">
      <div class="banner-info__header">
        <div class="banner__icon"></div>
        <h3>Новая коллекция французских авторов</h3>
      </div>
      <div class="banner-info__text">
        <p>
          Сложно сказать, почему акционеры крупнейших компаний призывают нас к новым свершениям,
          которые, в свою очередь, должны быть заблокированы в рамках своих собственных рациональных
          ограничений.
        </p>
        <p>
          Принимая во внимание показатели успешности, граница обучения кадров предопределяет высокую
          востребованность направлений прогрессивного развития.
        </p>
        <button class="btn-banner" type="submit"><span>Ознакомиться</span></button>
      </div>
    </div>
  </section>
</template>
<style lang="scss">
.banner {
  width: 100%;
  height: auto;
  background: url('/images/pic_section.png');
  background-size: cover;
  background-position: center;
  background-repeat: no-repeat;
  padding-top: 70px;
  padding-bottom: 70px;
  box-sizing: border-box;
  margin-bottom: 70px;
  @media (max-width: 1050px) {
    background: url('/images/pic_background_tablet.png');
    background-size: cover;
    background-position: center;
    background-repeat: no-repeat;
  }
  @media (max-width: 576px) {
    padding-top: 50px;
    padding-bottom: 50px;
    background-position: 30% center;
  }
  @media (max-width: 450px) {
    background-position: 30% center;
  }
  &__icon {
    min-width: 80px;
    height: 80px;
    background: url('/icons/star_section.svg');
    background-size: contain;
    background-position: center;
    background-repeat: no-repeat;
    @media (max-width: 768px) {
      min-width: 60px;
      height: 60px;
    }
    @media (max-width: 576px) {
      min-width: 50px;
      height: 50px;
    }
  }
  h3 {
    font-size: 40px;
    line-height: 100%;
    color: var(--white);
    @media (max-width: 820px) {
      width: 70%;
    }
    @media (max-width: 768px) {
      font-size: 30px;
      width: 50%;
    }
    @media (max-width: 706px) {
      width: 100%;
    }
    @media (max-width: 576px) {
      font-size: 24px;
    }
  }
}

.banner-info {
  width: 50%;
  @media (max-width: 1368px) {
    width: 70%;
  }
  @media (max-width: 820px) {
    width: 90%;
  }
  @media (max-width: 800px) {
    width: 100%;
  }
  &__header {
    display: flex;
    align-items: center;
    gap: 20px;
    margin-bottom: 20px;
    @media (max-width: 766px) {
      margin-bottom: 30px;
    }
    @media (max-width: 355px) {
      gap: 10px;
    }
  }
  &__text {
    font-size: 18px;
    line-height: 150%;
    color: var(--white);
  }
  p {
    margin-bottom: 20px;
    @media (max-width: 768px) {
      font-size: 18px;
      margin-bottom: 25px;
    }
    @media (max-width: 576px) {
      font-size: 16px;
      line-height: 140%;
      margin-bottom: 15px;
    }
  }
}
</style>

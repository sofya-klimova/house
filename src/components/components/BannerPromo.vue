<template>
  <div class="container">
    <section class="title-info">
      <div class="title-picture">
        <img src="/images/background_pic.png" alt="pigeon" />
      </div>
      <div class="title-text">
        <h1>Реплики картин от&nbsp;<span class="accent-text">Ink.&nbsp;House</span></h1>
        <h2>
          Высокое качество отрисовки на плотной бумаге или льняном холсте. Редкие произведения,
          доступные цены.
        </h2>
        <button type="submit" class="btn"><span>Продукция</span></button>
      </div>
    </section>
  </div>
</template>
<style lang="scss">
.title-info {
  display: flex;
  justify-content: center;
  align-items: flex-start;
  gap: 20px;
  .btn {
    width: 225px;
    @media (max-width: 768px) {
      width: 210px;
    }
    @media (max-width: 576px) {
      width: 178px;
    }
    @media (max-width: 320px) {
      width: 154px;
    }
  }
  @media (max-width: 890px) {
    gap: 30px;
  }
}
.title-picture {
  max-width: 540px;
  width: 50%;

  @media (max-width: 510px) {
    display: none;
  }
}
.title-text {
  max-width: 540px;
  width: 50%;
  padding: 144px 0px;
  @media (max-width: 1290px) {
    padding: 40px 0px;
  }
  @media (max-width: 1025px) {
    padding: 50px 0px 50px 0px;
  }
  @media (max-width: 770px) {
    padding: 35px 0px 35px 0px;
  }
  @media (max-width: 576px) {
    padding: 0;
  }

  @media (max-width: 680px) {
    padding: 0;
  }
  @media (max-width: 510px) {
    width: 100%;
  }
  h1 {
    margin-bottom: 20px;
    @media (max-width: 650px) {
      margin-bottom: 10px;
    }
    @media (max-width: 510px) {
      margin-bottom: 20px;
    }
  }
  h2 {
    margin-bottom: 60px;
    @media (max-width: 890px) {
      margin-bottom: 40px;
    }
    @media (max-width: 650px) {
      margin-bottom: 11px;
    }
    @media (max-width: 510px) {
      margin-bottom: 40px;
    }
  }
}

h1 {
  font-size: 60px;
  line-height: 110%;
  font-weight: 500;
  @media (max-width: 890px) {
    font-size: 40px;
    line-height: 100%;
    padding-top: 0px;
  }
  @media (max-width: 730px) {
    font-size: 36px;
  }
  @media (max-width: 410px) {
    font-size: 30px;
  }
}

h2 {
  font-weight: 500;
  font-size: 18px;
  line-height: 150%;
  color: var(--middle-dark-gray);
  @media (max-width: 890px) {
    font-size: 16px;
    line-height: 150%;
  }
  @media (max-width: 410px) {
    font-size: 14px;
    line-height: 150%;
  }
}
.accent-text {
  color: var(--green);
}

.itemsCards,
.section-container {
  margin-bottom: 70px;
  @media (max-width: 766px) {
    margin-bottom: 50px;
  }
}

.info {
  width: 100%;
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 30px;
  @media (max-width: 780px) {
    margin-bottom: 20px;
  }
  @media (max-width: 780px) {
    flex-direction: column;
    justify-content: flex-start;
    align-items: start;
    gap: 20px;
  }
  &__title {
    font-size: 40px;
    line-height: 110%;
    color: var(--dark-gray);
    @media (max-width: 1091px) {
      font-size: 30px;
    }
  }
}
</style>

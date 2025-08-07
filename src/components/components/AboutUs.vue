<script setup></script>
<template>
  <section class="info-about-us">
    <div class="about-us">
      <div class="about-us__picture"></div>
      <div class="about-us__info">
        <div class="info-title"><h3>Наша команда</h3></div>
        <div class="info-text">
          <p>
            Значимость этих проблем настолько очевидна, что базовый вектор развития позволяет
            оценить значение экспериментов, поражающих по своей масштабности и грандиозности. Мы
            вынуждены отталкиваться от того, что консультация с широким активом.
          </p>
        </div>
        <div class="info-icons">
          <div class="info-icons__first"></div>
          <div class="info-icons__second"></div>
          <div class="info-icons__third"></div>
        </div>
      </div>
    </div>
  </section>
</template>
<style lang="scss">
.info-about-us {
  width: 100%;
}
.about-us {
  display: flex;
  align-items: center;
  gap: 30px;
  @media (max-width: 1050px) {
    flex-direction: column;
    align-items: flex-start;
    gap: 40px;
  }
  &__picture {
    width: 41%;
    height: 440px;
    background: url('/pic_bottom.png');
    background-size: contain;
    background-position: center;
    background-repeat: no-repeat;
    @media (max-width: 1050px) {
      width: 100%;
      background-position: left;
      height: 504px;
    }
    @media (max-width: 576px) {
      height: 370px;
    }
    @media (max-width: 400px) {
      height: 286px;
    }
  }
  &__info {
    width: 59%;
    display: flex;
    flex-direction: column;
    gap: 20px;
    @media (max-width: 1050px) {
      width: 100%;
    }
    @media (max-width: 766px) {
      gap: 30px;
    }
    @media (max-width: 400px) {
      gap: 20px;
    }
  }
}

.info-title {
  h3 {
    font-size: 40px;
    line-height: 110%;
    color: var(--dark-gray);
    @media (max-width: 766px) {
      font-size: 30px;
    }
    @media (max-width: 576px) {
      font-size: 24px;
    }
  }
}

.info-text {
  p {
    font-size: 18px;
    line-height: 150%;
    color: var(--dark-gray);
    @media (max-width: 576px) {
      font-size: 16px;
      line-height: 140%;
    }
  }
}

.info-icons {
  display: flex;
  gap: 30px;
  height: 80px;

  &__first,
  &__second,
  &__third {
    width: 80px;
    height: 80px;
  }
  &__first {
    background: url('/icons/artist_01.png');
    background-size: contain;
    background-position: center;
    background-repeat: no-repeat;
  }
  &__second {
    background: url('/icons/artist_02.png');
    background-size: contain;
    background-position: center;
    background-repeat: no-repeat;
  }
  &__third {
    background: url('/icons/artist_03.png');
    background-size: contain;
    background-position: center;
    background-repeat: no-repeat;
  }
}
.info-about-us {
  width: 100%;
}
.about-us {
  display: flex;
  align-items: center;
  gap: 30px;
  @media (max-width: 1050px) {
    flex-direction: column;
    align-items: flex-start;
    gap: 40px;
  }
  &__picture {
    width: 41%;
    height: 440px;
    background: url('/images/pic_bottom.png');
    background-size: contain;
    background-position: center;
    background-repeat: no-repeat;
    @media (max-width: 1050px) {
      width: 100%;
      background-position: left;
      height: 504px;
    }
    @media (max-width: 576px) {
      height: 370px;
    }
    @media (max-width: 400px) {
      height: 286px;
    }
  }
  &__info {
    width: 59%;
    display: flex;
    flex-direction: column;
    gap: 20px;
    @media (max-width: 1050px) {
      width: 100%;
    }
    @media (max-width: 766px) {
      gap: 30px;
    }
    @media (max-width: 400px) {
      gap: 20px;
    }
  }
}

.info-title {
  h3 {
    font-size: 40px;
    line-height: 110%;
    color: var(--dark-gray);
    @media (max-width: 766px) {
      font-size: 30px;
    }
    @media (max-width: 576px) {
      font-size: 24px;
    }
  }
}

.info-text {
  p {
    font-size: 18px;
    line-height: 150%;
    color: var(--dark-gray);
    @media (max-width: 576px) {
      font-size: 16px;
      line-height: 140%;
    }
  }
}

.info-icons {
  display: flex;
  gap: 30px;
  height: 80px;

  &__first,
  &__second,
  &__third {
    width: 80px;
    height: 80px;
  }
  &__first {
    background: url('/icons/artist_01.png');
    background-size: contain;
    background-position: center;
    background-repeat: no-repeat;
  }
  &__second {
    background: url('/icons/artist_02.png');
    background-size: contain;
    background-position: center;
    background-repeat: no-repeat;
  }
  &__third {
    background: url('/icons/artist_03.png');
    background-size: contain;
    background-position: center;
    background-repeat: no-repeat;
  }
}
</style>

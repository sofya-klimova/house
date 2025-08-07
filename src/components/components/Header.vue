<script setup>
import HeaderBurger from './HeaderBurger.vue'
</script>

<template>
  <header class="header">
    <div class="header__menu">
      <div class="header__logo">
        <div class="header_logo_pic">
          <img src="/icons/Star_green_logo.svg" alt="logo" />
        </div>
        <div class="header_logo_text text_bold">Ink. House</div>
      </div>
      <nav class="header__nav">
        <div class="nav">
          <div class="nav_left">
            <a href="#" class="nav__link_0">Репродукции</a>
            <a href="#" class="nav__link_1">Новинки</a>
            <a href="#" class="nav__link_2">О нас</a>
          </div>
          <a href="#" class="nav__link_3">
            <svg
              width="24"
              height="24"
              viewBox="0 0 24 24"
              fill="none"
              xmlns="http://www.w3.org/2000/svg"
            >
              <g clip-path="url(#clip0_2_671)">
                <path
                  d="M9.24992 21.1667C9.75618 21.1667 10.1666 20.7563 10.1666 20.25C10.1666 19.7438 9.75618 19.3334 9.24992 19.3334C8.74366 19.3334 8.33325 19.7438 8.33325 20.25C8.33325 20.7563 8.74366 21.1667 9.24992 21.1667Z"
                  stroke="currentColor"
                  stroke-width="2"
                  stroke-linecap="round"
                  stroke-linejoin="round"
                />
                <path
                  d="M19.3334 21.1667C19.8397 21.1667 20.2501 20.7563 20.2501 20.25C20.2501 19.7438 19.8397 19.3334 19.3334 19.3334C18.8272 19.3334 18.4167 19.7438 18.4167 20.25C18.4167 20.7563 18.8272 21.1667 19.3334 21.1667Z"
                  stroke="currentColor"
                  stroke-width="2"
                  stroke-linecap="round"
                  stroke-linejoin="round"
                />
                <path
                  d="M1.91675 1.91663H5.58341L8.04008 14.1908C8.12391 14.6128 8.3535 14.9919 8.68866 15.2617C9.02383 15.5315 9.44322 15.6749 9.87341 15.6666H18.7834C19.2136 15.6749 19.633 15.5315 19.9682 15.2617C20.3033 14.9919 20.5329 14.6128 20.6167 14.1908L22.0834 6.49996H6.50008"
                  stroke="currentColor"
                  stroke-width="2"
                  stroke-linecap="round"
                  stroke-linejoin="round"
                />
              </g>
              <defs>
                <clipPath id="clip0_2_671">
                  <rect width="22" height="22" fill="white" transform="translate(1 1)" />
                </clipPath>
              </defs>
            </svg>
          </a>
        </div>
      </nav>
    </div>
    <div class="mobile-menu">
      <HeaderBurger />
    </div>
  </header>
</template>

<style lang="scss">
.header {
  width: 100%;
  height: 100px;
  background-color: var(--light-green);
  display: flex;
  align-items: center;
  justify-content: center;
  padding: 0px 165px;
  margin: 0 auto;
  @media (max-width: 950px) {
    padding: 0 39px;
  }
  @media (max-width: 730px) {
    padding: 0 33px;
  }
  @media (max-width: 680px) {
    margin-bottom: 50px;
  }
  @media (max-width: 320px) {
    margin-bottom: 60px;
  }
  @media (max-width: 509px) {
    padding: 0;
    flex-direction: column;
    height: 640px;
  }
  &__menu,
  &__logo {
    display: flex;
    justify-content: space-between;
    align-items: center;
  }
  &__menu {
    width: 100%;
    @media (max-width: 730px) {
      flex-direction: column;
      align-items: start;
      gap: 10px;
    }
    @media (max-width: 509px) {
      flex-direction: column;
      align-items: start;
      justify-content: center;
      gap: 0px;
      height: 320px;
    }
  }
  &__logo {
    width: 143px;
    height: 35px;
    gap: 8px;
    @media (max-width: 730px) {
      margin: 0 auto;
    }
    &_pic {
      width: 35px;
      height: 35px;
    }
  }
  &__nav {
    @media (max-width: 730px) {
      border-top: 1px solid var(--light-gray);
      padding-top: 16px;
      width: 100%;
    }
    @media (max-width: 509px) {
      display: none;
    }
  }
  @media (max-width: 730px) {
    height: 123px;
    position: relative;
    display: flex;
    align-items: center;
    justify-content: space-between;
  }
  @media (max-width: 509px) {
    justify-content: center;
    background-color: var(--white);
  }
}

@media (min-width: 509px) {
  .mobile-menu {
    display: none;
  }
}

@media (max-width: 509px) {
  .burger-toggle {
    display: none;
  }

  .mobile-menu {
    width: 100%;
    height: 320px;
    background-color: var(--light-green);
    padding: 0px 15px 0px 15px;
    display: flex;
    justify-content: space-between;
    align-items: center;
    position: relative;
  }
}

.nav {
  display: flex;
  justify-content: space-between;
  align-items: center;
  &__link {
    &_1 {
      margin-left: 58px;
    }
    &_2 {
      margin-left: 60px;
    }
    &_3 {
      margin-left: 60px;
      color: var(--dark-gray);
      &:hover {
        color: var(--dark-green);
      }
      &:focus {
        color: var(--dark-green);
        border-radius: 5px;
      }
      &:active {
        color: var(--dark-green);
        border-radius: 5px;
      }
    }
    &_nav-left {
      display: flex;
    }
    @media (max-width: 730px) {
      justify-content: flex-start;
      align-items: center;
      &_1 {
        margin-left: 60px;
      }
      &_2 {
        margin-left: 59px;
      }
      &_3 {
        justify-self: flex-end;
        margin-left: 0;
      }
    }
    @media (max-width: 509px) {
      &_3 {
        align-self: center;
      }
    }
  }
}
.nav_cart {
  display: inline-block;
  width: 24px;
  height: 24px;
}

.nav__link:hover {
  color: var(--green);
}
</style>
